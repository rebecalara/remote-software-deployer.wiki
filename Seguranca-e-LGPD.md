# Segurança e LGPD

## Autenticação

- **Login no AD:** o backend faz o bind com o usuário e a senha digitados e descarta a senha.
  Não existe senha local. O usuário é convertido para minúsculas, e o banco exige isso
  (CHECK).
- **Nome de usuário validado antes do bind:** só letras, números, `.`, `_` e `-` (o `@` só
  quando o próprio usuário digita o UPN). Um nome com caracteres que mudariam o DN é recusado
  sem conectar ao AD.
- **LDAPS** com TLS 1.2 ou mais e o certificado sempre conferido (CA da organização pelo
  `NODE_EXTRA_CA_CERTS`). Com `ldap://` para fora da máquina, o backend avisa no log.
- **Token JWT** HS256, algoritmo fixo na assinatura e na conferência (um token em outro
  algoritmo, ou `alg: none`, é recusado). O backend não sobe sem um `JWT_SECRET` de pelo menos
  32 caracteres. Validade padrão: 8 h. No navegador, o token fica no `sessionStorage` (some ao
  fechar a aba) e é validado ao ler.
- **Limite de tentativas:** 5 por IP em 15 minutos; a sexta responde 429 sem consultar o AD.
  O IP vem do `X-Forwarded-For` só quando a conexão chega do Caddy local. AD fora do ar
  responde 503 e não conta.
- **Mensagens genéricas:** senha errada e usuário sem cadastro dão a mesma resposta.

## Autorização

- Perfis ADMIN, OPERATOR e VIEWER, guardados no banco do RSD.
- Todo controller, exceto o login e o `/health`, passa pelo `JwtAuthGuard` (token) e pelo
  `RolesGuard` (perfil, declarado em cada rota de escrita). A tela esconde o que o perfil não
  pode fazer, mas quem decide é a API (403).
- Rotas de "minhas implantações" usam o usuário do token, nunca um parâmetro da requisição.

## Proteções

| Ameaça | Proteção |
|---|---|
| Execução de comando arbitrário | O sistema não executa scripts digitados. O comando-base vem do tipo (MSI/EXE); os argumentos do catálogo são tokens validados por lista de caracteres e vão como parâmetros de `Start-Process`, nunca montados como texto, `Invoke-Expression` ou `cmd /c` |
| Instalador adulterado | SHA-256 calculado pelo servidor no envio e conferido **na estação** antes de executar; se não bater, nada é executado |
| Arquivo errado no catálogo | O cabeçalho é conferido no envio (MSI: assinatura OLE; EXE: `MZ`). É checagem de engano, não garantia de que o programa é benigno |
| Troca do instalador na estação | Pasta temporária `C:\ProgramData\RSD\<alvo>` criada pela sessão remota com ACL só para SYSTEM e Administradores, sem herança; uma pasta pré-criada por outra conta, ou uma junção, faz a implantação parar antes de copiar |
| Reinício forçado | Em MSI, `REBOOT` só aceita `ReallySuppress`, e o script acrescenta `REBOOT=ReallySuppress` por último. Um EXE pode reiniciar por conta própria (limitação documentada) |
| Desinstalação pelo comando do fabricante | Desligada por padrão. O comando nunca vem do navegador: é relido da estação e precisa ser idêntico ao do inventário; só `.exe` em Program Files, sem ferramentas do sistema (`cmd`, `powershell`, `msiexec`…), sem metacaracteres; as mesmas regras são conferidas no servidor e na estação |
| Injeção de SQL | Consultas pelo Prisma, com parâmetros |
| Fórmula no CSV | Texto que começa com `=`, `+`, `-`, `@`, tab ou CR recebe um apóstrofo |
| Script no navegador | CSP `default-src 'self'`, `script-src 'self'`, `style-src 'self'`, `frame-ancestors 'none'`, sem `unsafe-*`; também HSTS, `X-Content-Type-Options`, `X-Frame-Options` e `Referrer-Policy` |
| Backend exposto | Escuta só em `127.0.0.1`; só o Caddy, na mesma máquina, fala com ele |
| Upload abusivo | Limite de tamanho no Caddy (600 MB), no backend (configurável) e na tela; corpo recusado é descartado até 2× o limite e depois a conexão é fechada |
| Implantação duplicada | Trava do banco na criação: a mesma implantação já em andamento na máquina é recusada |

## Segredos

- Nenhum segredo no repositório: só os modelos `.env.example`, sem valores. Um teste varre o
  repositório procurando chaves no formato de license key do New Relic.
- No servidor, `backend.env` (credencial do `rsd_app`, segredo do JWT, conta do AD) é legível
  só pela conta do serviço e pelos administradores; `deploy.env` (credencial do `rsd_owner`),
  só pelo runner e pelos administradores.
- A senha da conta do serviço do Windows e o token de registro do runner são digitados no
  preparo do servidor e não ficam em arquivo.
- Caminhos do Windows nos arquivos `.env` ficam entre aspas simples (entre aspas duplas, o
  dotenv trocaria `\r` e `\n` por quebra de linha).
- No WinRM, a credencial vai ao script só pela entrada padrão, e a senha é filtrada da saída
  antes de virar log.

## LGPD e pseudonimização

- `SECURITY_EVENTS_INCLUDE_PII`, padrão **`false`**: o usuário vira `usuário#<hash>` (SHA-256
  com o `JWT_SECRET` como sal, 12 caracteres) e o IP vira o prefixo de rede (/24 no IPv4, /48
  no IPv6). Vale para os eventos de segurança e para os logs comuns (login e inventário). O
  pseudônimo é o mesmo nos dois, para cruzar um log com o evento.
- No login com falha, o usuário digitado só entra no evento se passar na regra de nomes;
  senão, vira `<inválido>` (é comum alguém digitar a senha no campo de usuário).
- Dados guardados no banco: usuário, nome de exibição e perfil de quem usa; nome, sistema
  operacional e setor das máquinas (do AD); o histórico de implantações. Não há dado de
  cidadão.
- A política de retenção será definida com a TI no piloto ([Roadmap](Roadmap)).

## Auditoria de segredos no New Relic

O script `deploy/check-newrelic-secrets.ps1` prova, com o agente de verdade, que nenhum segredo
do `backend.env` vai para o New Relic. Com o log do agente em `trace`, o agente grava cada envio
("Posting to …", com o corpo). O script procura cada segredo nesses logs e mostra só o nome, as
contagens e as linhas, nunca o valor. Ele termina com código 0 (nenhum vazamento), 1
(vazamento) ou 2 (inconclusivo: nenhum envio gravado).

- **Defeito do agente 14.12.0:** a opção `audit_log` é ignorada
  (`Logger.prototype.configure`, em `lib/util/logger.js`, não copia o `auditLogging`). Por
  isso a conferência usa `NEW_RELIC_LOG_LEVEL='trace'`, que o próprio agente trata como audit.
- **Única ocorrência esperada da chave do New Relic:** no JSON de configuração que o agente
  envia ao próprio coletor (métodos `connect`, `preconnect` e `agent_settings`).
- **Resultado no ambiente de demonstração (27/11/2026):** 20 envios conferidos, **0
  ocorrências** da senha do banco, do segredo do JWT, da senha da conta do AD e de uma senha
  digitada num login errado. As versões anteriores do script davam resultado errado: uma deixava
  de fora o log principal e dava "verde" sem conferir nada; outra contava como vazamento a
  configuração que o agente manda ao coletor. As duas foram corrigidas e cobertas por testes.
