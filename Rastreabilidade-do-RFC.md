# Rastreabilidade do RFC

Estado em 27/11/2026. Cada linha aponta onde o requisito está no sistema.

Legenda: ✅ implementado · 🟡 parcial · 🔀 divergência consciente (explicada) · 🗺️ no
[Roadmap](Roadmap) · ❌ não implementado, sem previsão.

## Requisitos funcionais

| RF | Requisito | Situação | Evidência |
|---|---|---|---|
| RF01 | Autenticação com credenciais institucionais | ✅ | Bind LDAP/LDAPS no AD; token JWT HS256; perfis ADMIN, OPERATOR e VIEWER (`auth.service.ts`) |
| RF02 | Visualizar máquinas | ✅ | Sincronização com o AD (padrão 60 min e botão); status do WinRM pela porta 5985 (padrão 15 min e botão "Verificar WinRM") |
| RF03 | Selecionar uma ou mais máquinas | ✅ | Passo 1 da Nova Implantação; "selecionar todas" respeita o filtro; limite configurável (padrão 50) |
| RF04 | Cadastrar softwares | ✅ | Catálogo MSI/EXE, envio com SHA-256 calculado pelo servidor, desativar/reativar; versão, tipo, argumentos e arquivo travados depois da primeira implantação |
| RF05 | Executar instalações remotas | ✅ | Fila com 10 em paralelo, WinRM/PowerShell; validado em VMs reais na Azure |
| RF06 | Acompanhar status | ✅ | Monitoramento com a fase de cada máquina, atualizado a cada 3 s |
| RF07 | Consultar histórico | ✅ | Filtros no endereço, paginação no servidor, exportação CSV |
| RF08 | Inventário de software por máquina | ✅ | Painel da máquina; consulta ao vivo, só leitura; refeita depois de cada implantação |
| RF09 | Registrar resultado | ✅ | Status e código de saída por máquina; mensagens próprias para os códigos do Windows Installer |
| RF10 | Mensagens de sucesso e falha | ✅ | Fase e motivo de cada falha |
| RF11 | Pesquisar e filtrar máquinas | ✅ | Busca por nome, sistema operacional e setor; filtro por setor (OU do AD) e por status |
| RF12 | Informações detalhadas das máquinas | 🟡 + 🗺️ | Dados do AD e inventário. IP, CPU, RAM e disco do mockup ficaram para o roadmap |
| RF13 | Visualizar logs de execução | ✅ | Log por máquina, com hora e nível, no Monitoramento e no Histórico |

**13 de 13 RF atendidos**, o RF12 em nível básico.

## Requisitos não funcionais

| RNF | Requisito | Situação | Evidência |
|---|---|---|---|
| RNF01 | Interface intuitiva | ✅ | Revisão visual das telas; mensagens em português claro; explicações nas dicas |
| RNF02 | Autenticação segura | ✅ | LDAPS com a CA da organização; HS256 fixo; segredo de pelo menos 32 caracteres; limite de tentativas por IP; nenhuma senha guardada |
| RNF03 | Resposta abaixo de 5 s | ✅ | Medido: com 1000 máquinas, busca de 7 a 16 ms e abertura da tela em 293 ms; Histórico com 200 mil implantações em até 494 ms (ver [Desempenho](Desempenho-e-Limites)) |
| RNF04 | Logs das operações | ✅ | Implantações e logs por máquina no banco; login, 401, 403, catálogo e implantações como eventos de segurança, pseudonimizados por padrão |
| RNF05 | Integridade dos dados | ✅ | CHECK, únicos e chaves estrangeiras; nenhuma rota edita ou apaga o histórico; `pg_dump` antes de cada migração |
| RNF06 | Execução simultânea | ✅ | `TargetQueue` com 10 em paralelo, trava por máquina, trava do banco contra implantação duplicada |
| RNF07 | Arquitetura modular | ✅ | Módulos do NestJS por domínio |
| RNF08 | Disponível no horário da TI | ✅ | Hospedado na Azure, com deploy automático, monitor sintético e alerta por e-mail |
| RNF09 | Registros auditáveis | ✅ | Igual ao RNF04 |
| RNF10 | Navegadores modernos | 🟡 | Usado no Chrome e no Edge; teste registrado no Firefox pendente |

## Regras de negócio

| RN | Regra | Situação | Observação |
|---|---|---|---|
| RN01 | Só usuários autenticados | ✅ | Guard de token em todos os controllers, exceto o login e o `/health` |
| RN02 | Só máquinas disponíveis recebem instalação | 🔀 | Ver abaixo |
| RN03 | Exige máquina e software | ✅ | O assistente não avança sem seleção; o servidor valida de novo |
| RN04 | Toda instalação no histórico | ✅ | A implantação é criada antes de executar; nenhuma rota a edita ou apaga |
| RN05 | Resultado de cada instalação | ✅ | Status e código por máquina; "Parcial" calculado |
| RN06 | Ações registradas para auditoria | ✅ | Igual ao RNF04 |
| RN07 | Impedir instalação em máquina indisponível | 🔀 | Igual ao RN02 |
| RN08 | Só a TI autorizada executa | ✅ | Usuário cadastrado com perfil ADMIN ou OPERATOR e conta do AD; o WinRM usa uma conta de serviço |

**Divergência consciente — RN02, RN07 e FA02.** Máquina que saiu do AD é bloqueada no
servidor (409). Máquina que não respondeu no WinRM recebe só um **aviso**, sem bloquear: o
status tem até 15 minutos de atraso, e bloquear impediria uma máquina que acabou de ser
ligada. Na execução, uma máquina sem resposta falha na fase de conexão, **antes de copiar ou
executar qualquer coisa**, e a falha fica registrada. Na prática, a instalação não acontece
em máquina indisponível; o que muda é o momento da recusa.

## Fluxos alternativos

| FA | Fluxo | Situação | Observação |
|---|---|---|---|
| FA01 | Credenciais inválidas | ✅ | 401 genérico, limite de tentativas, aviso de Caps Lock |
| FA02 | Máquina indisponível | 🔀 | Ver a divergência acima |
| FA03 | Falha durante a instalação | ✅ | Fase, motivo e código registrados; "Parcial" quando só algumas falham |
| FA04 | Software não encontrado | ✅ | Instalador ausente ou software desativado: 409 na criação; arquivo ausente na execução: a máquina falha com a mensagem, sem executar |
| FA05 | Sessão expirada por inatividade | 🟡 + 🗺️ | A sessão expira por tempo fixo (8 h) e ao fechar a aba, e volta ao login com aviso. A inatividade não é medida; no roadmap, token curto com renovação e revogação |

## Itens de stack prometidos no RFC

| Item | Situação | Justificativa |
|---|---|---|
| React, TypeScript, Vite, Tailwind, NestJS, PostgreSQL, Prisma, AD/LDAP, WinRM/PowerShell | ✅ | — |
| Swagger (documentação da API) | 🔀 | A API é interna (só o frontend a usa); está documentada na página [API](API), conferida contra os controllers |
| Winston (logs) | 🔀 | Substituído pelo `AppLogger`, que estende o logger do NestJS: escreve na saída padrão (gravada em arquivo pelo serviço) e envia ao New Relic com os segredos mascarados |
| HTTPS | ✅ | Caddy com certificado Let's Encrypt |
| Log de auditoria, inclusive das autenticações | ✅ | Eventos `auth.login`, `auth.token`, `authz.forbidden`, `deployment.*` e `catalog.software.*` |
| LGPD — dados mínimos | ✅ | Usuário pseudonimizado (hash SHA-256 com o `JWT_SECRET` como sal, 12 caracteres) e IP em /24, por padrão |
| LGPD — retenção conforme política | 🗺️ | A definir com a TI no piloto |

## Protótipo × sistema

| No protótipo | No sistema | Classificação |
|---|---|---|
| Máquinas com IP, CPU %, RAM %, "Ocupado", "Exportar" | Sem IP, CPU e RAM (o AD não fornece); status = resposta do WinRM | IP e hardware 🗺️; CPU/RAM em tempo real ❌ (monitorar uso está fora do escopo) |
| Catálogo com categoria | Sem categoria; com tipo, SHA-256 e tamanho | ❌ (cosmético) |
| Nova Instalação em 4 passos | 3 passos (o Revisar inicia a execução) | 🔀 simplificação |
| Monitoramento com % de progresso | Fase por máquina (conectando, copiando, conferindo o hash, instalando) | 🔀 o Windows Installer não informa porcentagem pelo WinRM; a fase é o dado real |
| Busca global e notificações | Não há | Notificações 🗺️; busca global ❌ |
| Gestão de usuários e agendamento | Não há | **Fora do escopo do RFC (seção 2.6)**; no roadmap como evolução |
| Logotipo da organização | Identidade visual própria (`>rsd_`) | 🔀 o sistema não é um sistema oficial da organização |

## Entregas além do RFC

Desinstalação (MSI pelo ProductCode e, como exceção controlada, pelo comando silencioso do
fabricante); inventário refeito depois de cada implantação; status "Parcial"; bloqueio de
implantação duplicada com trava do banco; verificação periódica do WinRM; exportação CSV com
proteção contra fórmulas; campos de execução do catálogo travados depois da primeira
implantação; pasta temporária protegida por ACL na estação; testes de carga com 200 mil
implantações e índices escolhidos pelo plano de execução; identidade visual própria;
observabilidade com LGPD por padrão e auditoria de segredos.

## KPIs do RFC (seção 1.6)

| KPI | Situação |
|---|---|
| Pelo menos 10 máquinas simultâneas | ✅ por desenho (fila de 10, configurável até 20); no piloto, 5 máquinas reais começaram no mesmo segundo e a implantação levou o tempo da mais lenta (22 s), não a soma. Falta medir com 10 ou mais |
| Resposta média abaixo de 3 s | ✅ medido (até ~0,5 s nas consultas mais pesadas) |
| −50% no tempo de instalação | 🟡 parcialmente medido: no piloto, 5 a 14 s por estação (MSI e EXE) e 22 s para 5 estações em paralelo. Falta a comparação com o processo atual, com uso contínuo |
| Sucesso acima de 90% | 🟡 parcialmente medido: as falhas do piloto vieram do ambiente (máquina fora do DNS, sessão WinRM recusada pelo firewall), registradas com fase e motivo. Uma tarde de testes não basta para a taxa; o Dashboard já calcula a das últimas 24 h |
| −50% de intervenções manuais | ⏳ a medir com uso contínuo |

## Piloto numa rede real (30/11/2026)

Uma tarde de testes na rede da organização que originou o projeto, em estações liberadas pela
TI. Nomes de máquinas, contas e endereços ficam fora desta página.

| Teste | Resultado |
|---|---|
| Inventário de uma estação | ✅ 24 programas listados |
| Instalação EXE (Notepad++, `/S`) | ✅ Concluído em 14 s, código 0 |
| Instalação MSI (PuTTY) | ✅ Concluído em 5 s, código 0 |
| Desinstalação MSI a partir do inventário | ✅ Concluído em 2 s; o programa saiu do inventário |
| 5 máquinas ao mesmo tempo | ✅ status **Parcial** em 22 s: 3 concluídas; 1 falhou na fase de DNS (nome que não existe mais no DNS) e 1 na abertura da sessão WinRM (firewall/perfil de rede). Uma falha não afetou as outras |
| Desinstalação nas mesmas 5 máquinas | ✅ Parcial: 3 concluídas em 2 s cada; as 2 falhas se repetiram, coerentes |
| Reinstalar um MSI já instalado | ✅ código 0 (o Windows Installer entrou em modo de manutenção); mostrou por que a conferência "já instalado" precisa voltar (ver abaixo) |
| Histórico e exportação CSV, com e sem filtro | ✅ uma linha por máquina, com quem fez, resultado e código de saída; o CSV respeita os filtros da tela |

**Achados do piloto (e o que mudou por causa deles):**

- **PowerShell em modo restrito (ConstrainedLanguage)** no servidor e nas estações, imposto
  pela organização. Os scripts da versão 1.0 usam recursos que esse modo proíbe (`class`, COM,
  tipos .NET), e a primeira tentativa falhou antes de copiar qualquer coisa. Os scripts de
  implantação e de inventário foram reescritos só com o que o modo permite, e os testes acima
  rodaram com essa versão, guardada na branch `teste/modo-restrito` (experimental, sem merge).
  A versão definitiva, com testes automatizados no modo restrito, está no [Roadmap](Roadmap).
- **"Porta aberta" não é "WinRM pronto":** uma estação respondia na porta 5985, mas recusava
  a sessão. O RSD registrou a falha com a mensagem do Windows, na fase certa.
- **Ouvinte do WinRM só em IPv4:** a máquina do servidor não conseguiu ser destino de si
  mesma, porque ao chamar o próprio nome usa IPv6. Recomendação à TI: incluir IPv6 no filtro
  da GPO.
- **Certificado da CA interna em SHA-1:** o Node 22 recusa. Para o piloto, o algoritmo foi
  aceito só naquela execução; a recomendação à TI é renovar a CA com SHA-256.
- **Máquinas no AD que não existem mais no DNS:** aparecem como "sem resposta" e falham na
  fase de DNS, sem atrasar as outras.
