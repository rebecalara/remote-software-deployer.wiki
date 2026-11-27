# Decisões de Arquitetura

Cada seção segue o formato: contexto, decisão, alternativas descartadas e consequências. O
registro completo, com datas, fica no repositório.

---

## 1. Backend em NestJS

**Contexto.** O backend tem vários domínios (autenticação, máquinas, catálogo, implantações,
inventário) e regras de permissão por rota. O frontend já era TypeScript.

**Decisão.** NestJS 11 com TypeScript, um módulo por domínio, injeção de dependência e guards
próprios para o token e o perfil.

**Alternativas descartadas.**
- **Express puro:** menos estrutura; os guards, a validação e a organização em módulos
  teriam de ser escritos à mão.
- **NestJS 12:** passou a publicar só ESM, o que quebrava o Jest com o Node 22 e o
  TypeScript em CommonJS fixados no projeto. Ficou a linha 11, travada em versão exata.

**Consequências.** Cada domínio é testável isoladamente (mais de 1100 testes no backend). O
Passport não foi usado: com uma estratégia só (JWT), um guard próprio de ~30 linhas resolve.

---

## 2. PostgreSQL com Prisma 5.22

**Contexto.** O histórico de implantações precisa de integridade (chaves estrangeiras, CHECK,
únicos) e de consultas com filtros em volume.

**Decisão.** PostgreSQL com o Prisma **5.22.0**, travado em versão exata, e migrações
versionadas, aplicadas pelo deploy.

**Alternativas descartadas.**
- **Prisma 6 ou mais novo:** mudou de forma, deixando de ter os comandos clássicos de
  migração que o projeto usa.
- **TypeORM ou SQL puro:** mais código e menos segurança de tipos nas consultas.

**Consequências.** Regras que o Prisma não declara (como o CHECK de usuário em minúsculas e o
"software do catálogo OU produto do inventário") ficam em migrações escritas à mão. O Prisma
5.22 não mapeia o erro 23001 (`RESTRICT`); o código o reconhece pela mensagem.

---

## 3. WinRM e PowerShell, sem agente nas estações

**Contexto.** As estações já são Windows com WinRM e compartilhamento administrativo,
controlados por GPO. Instalar um agente em cada máquina exigiria implantá-lo antes, que é o
próprio problema a resolver.

**Decisão.** O backend chama o `powershell.exe` 5.1 do Windows como processo filho, um por
máquina, com scripts fixos e versionados. Os parâmetros vão em JSON pela entrada padrão. O
instalador é copiado pelo SMB (porta 445) e executado pela sessão WinRM (porta 5985), com
Kerberos/NTLM.

**Alternativas descartadas.**
- **Biblioteca WinRM em Node:** pouca manutenção, quase sempre só Basic/NTLM, sem Kerberos
  e sem cópia de arquivo.
- **PowerShell 7 no Linux:** o cliente WSMan para Linux foi descontinuado.
- **`Copy-Item -ToSession` pelo próprio WinRM:** medido de 7 a 30 vezes mais lento que o SMB.
- **Agente próprio:** fica como evolução no roadmap.

**Consequências.** O servidor do RSD precisa ser Windows e estar na mesma rede das estações.
Cada máquina recebe uma cópia do instalador a partir do servidor (limite de banda). Os
argumentos do catálogo vão sempre como parâmetros de `Start-Process`, nunca montados como
texto de comando.

---

## 4. Login no AD, sem senha guardada

**Contexto.** Os técnicos já têm conta de rede. Uma senha local seria mais uma credencial para
proteger e esquecer.

**Decisão.** O login faz o bind no AD com o usuário e a senha digitados e descarta a senha. O
RSD guarda só o usuário e o perfil. As implantações usam uma conta de serviço própria, nunca a
conta de quem está logado.

**Alternativas descartadas.**
- **Senha local (campo de hash no usuário):** proposta num pull request e recusada; quebra a
  regra de credencial única.
- **Usar a conta do usuário no WinRM:** exigiria guardar a senha durante a sessão.

**Consequências.** Sem o AD, ninguém entra (503, sem contar como tentativa errada). O cadastro
de quem pode usar o sistema é feito pela TI, por script.

---

## 5. LDAPS com a CA da organização

**Contexto.** No bind, a senha do usuário trafega até o controlador de domínio.

**Decisão.** `ldaps://` com TLS 1.2 ou mais e o certificado sempre conferido. A CA interna é
passada ao Node pelo `NODE_EXTRA_CA_CERTS`, no ambiente do serviço.

**Alternativas descartadas.** `ldap://` sem criptografia (fica só para o ambiente local, com
aviso no log se apontar para fora da máquina) e desligar a verificação do certificado.

**Consequências.** O nome no endereço precisa constar do certificado do AD. O nome de usuário é
validado antes do bind (sem caracteres que mudariam o DN).

---

## 6. Fila em memória, 10 máquinas em paralelo

**Contexto.** O RFC pede pelo menos 10 máquinas simultâneas. Uma estação não pode receber duas
instalações ao mesmo tempo (o Windows Installer recusa com o código 1618).

**Decisão.** Fila própria em memória (`TargetQueue`), com `DEPLOYMENT_MAX_PARALLEL` (padrão
10, teto 20) e trava por máquina. A criação de implantações usa uma trava do PostgreSQL
(`pg_advisory_xact_lock`) para recusar uma implantação igual em andamento.

**Alternativas descartadas.**
- **Redis + BullMQ:** mais infraestrutura sem ganho num processo único.
- **`Invoke-Command` com a lista de máquinas:** devolve tudo só no fim, sem status por
  máquina nem tempo limite individual.

**Consequências.** A fila é por processo. Na subida do backend, máquinas que estavam pendentes
ou em execução viram "Falhou", com o aviso para conferir a máquina. Com mais de uma instância,
a fila teria de ir para o banco.

---

## 7. Caddy na frente do backend

**Contexto.** O sistema é publicado na internet e precisa de HTTPS, cabeçalhos de segurança e
um só endereço para o frontend e a API.

**Decisão.** Caddy com certificado automático (Let's Encrypt), HSTS, Content-Security-Policy
`default-src 'self'` sem `unsafe-*`, `frame-ancestors 'none'`, limite de 600 MB no corpo e
`/api` encaminhado para o backend em `127.0.0.1:3000`. A API de administração do Caddy fica
desligada (`admin off`).

**Alternativas descartadas.** IIS (mais configuração para o certificado automático) e expor o
Node diretamente.

**Consequências.** O backend não escuta na rede; o `X-Forwarded-For` só é aceito quando a
conexão vem do próprio Caddy. Uma mudança no Caddyfile exige reiniciar o serviço (não há
`reload` com `admin off`); o script de preparo valida e volta o arquivo anterior se o serviço
não subir.

---

## 8. Runner self-hosted no servidor

**Contexto.** O backend é compilado no próprio Windows (o motor do Prisma precisa ser o do
Windows), e o servidor não deve aceitar conexões administrativas vindas da internet.

**Decisão.** Um runner do GitHub Actions no servidor, com as labels `self-hosted`, `windows` e
`rsd-app`, rodando como uma conta local sem administração e sem logon interativo, por RDP ou
pela rede. O job de deploy só roda em push na `main`, no environment `production`.

**Alternativas descartadas.** Deploy a partir de um runner da nuvem do GitHub, que exigiria
abrir o WinRM ou o SSH do servidor para a internet.

**Consequências.** Pull requests (inclusive de forks) nunca executam no servidor. O runner só
consulta, inicia e para o serviço `rsd-backend`, e só lê o arquivo com a credencial de
migração. Um rollback automático volta o código se o health check falhar.

---

## 9. New Relic em vez de Grafana

**Contexto.** O Playbook do curso pede observabilidade com New Relic.

**Decisão.** Agente `newrelic` 14.12.0 no backend, **opcional**: sem a chave, nem é carregado.
APM, logs do backend (com segredos mascarados), eventos de segurança, monitor sintético e
alerta por e-mail.

**Alternativas descartadas.**
- **Grafana + Prometheus + Loki:** mais três serviços para hospedar e manter.
- **Agente de navegador do New Relic:** exigiria abrir a CSP para script e conexão de
  terceiros e enviaria as URLs visitadas para fora.

**Consequências.** Os dados vão para um serviço de fora. Por isso o mascaramento, a
pseudonimização por padrão e a auditoria de segredos (ver [Observabilidade](Observabilidade)).

---

## 10. LGPD por padrão

**Contexto.** Logs e eventos de segurança citam quem fez o quê e de onde, e vão para um serviço
externo.

**Decisão.** `SECURITY_EVENTS_INCLUDE_PII` com padrão `false`: o usuário vira um hash curto
(SHA-256 com o `JWT_SECRET` como sal, 12 caracteres) e o IP vira o prefixo de rede (/24), nos
eventos e nos logs comuns. O mesmo hash aparece nos dois, para cruzar um log com o evento.

**Alternativas descartadas.** Nome e IP em texto por padrão (era o comportamento inicial;
revisto) e tirar o usuário dos logs (perderia o motivo de cada falha de login).

**Consequências.** Para identificar alguém, é preciso a chave do servidor. A retenção dos
dados será definida com a TI no piloto.

---

## 11. Identidade visual própria

**Contexto.** O sistema é um TCC, não um sistema oficial da organização, e o repositório é
público.

**Decisão.** Marca própria (`>rsd_`, a grade de quadrados coloridos), sem brasão nem logotipo
institucional. A tela de login respeita "reduzir movimento" do sistema operacional, e as
fontes são servidas pelo próprio sistema (sem chamada a serviços externos).

**Alternativas descartadas.** O logotipo da organização, usado no protótipo.

**Consequências.** As capturas de tela da documentação usam só dados fictícios do ambiente
de demonstração.
