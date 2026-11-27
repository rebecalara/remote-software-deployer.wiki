# Instalação e Deploy

Três situações: rodar no computador de desenvolvimento, preparar um servidor e publicar
versões novas automaticamente. Os comandos completos estão no
[README do repositório](https://github.com/rebecalara/remote-software-deployer#como-rodar-localmente).

## 1. Rodar localmente

**Pré-requisitos:** Node.js 22.x (o Node 24 quebra o Prisma 5), Docker e um shell `sh`. A
implantação de verdade só funciona com o backend no Windows; em outro sistema, o resto funciona
e a implantação aparece como indisponível.

1. **Banco e AD fictício em Docker:** PostgreSQL 18.6 e OpenLDAP. O script
   `docker/ldap/setup-dev.sh` cria a conta de serviço de leitura, 16 computadores fictícios
   em 7 setores, os usuários de teste e as permissões; pode rodar de novo sem duplicar nada.
2. **Backend:** `npm ci`, copiar o `.env.example` para `.env` e preencher, `npm run
   db:generate`, `npm run db:deploy`, cadastrar os usuários de teste na tabela `User` e `npm
   run start:dev` (`http://127.0.0.1:3000/health`).
3. **Frontend:** `npm ci` e `npm run dev`. O Vite repassa `/api` para o backend.

Use `127.0.0.1`, e não `localhost`, no banco e no LDAP: no Windows, `localhost` pode ir
primeiro para o IPv6 `::1`, onde outro programa pode aceitar a conexão sem responder.

**Pasta de instaladores:** fora do repositório e fora do OneDrive. O backend recusa as duas
localizações (o OneDrive trava arquivos no meio da gravação).

## 2. Preparar o servidor (uma vez)

O servidor é um Windows Server na mesma rede das estações, no domínio, com o Caddy instalado.
O script `deploy/provision-app.ps1`, rodado por um administrador, prepara tudo e pode rodar de
novo com segurança (só completa o que falta).

```powershell
.\deploy\provision-app.ps1 -PublicHost <domínio-público>
```

O que ele faz:

1. **Pastas** `C:\rsd\...` com permissões próprias, sem herança.
2. **Node.js, Git e PostgreSQL** em versões exatas, com o SHA-256 e a assinatura do
   instalador conferidos antes de instalar. O PostgreSQL só aceita conexões locais.
3. **Banco e papéis:** `rsd_owner` (migrações) e `rsd_app` (só dados), com senhas geradas no
   próprio servidor (ver [Modelo de Dados](Modelo-de-Dados)).
4. **Arquivos de configuração** fora do repositório: `C:\rsd\config\deploy.env` (só o runner
   lê) e `C:\rsd\config\backend.env` (só a conta do serviço lê). O `backend.env` é criado a
   partir do modelo `deploy/backend.env.example` só se não existir.
5. **Contas:** "Fazer logon como serviço" para a conta de serviço do domínio; conta local do
   runner sem administração e sem logon local, por RDP ou pela rede.
6. **Serviço `rsd-backend`** (WinSW) com a conta de serviço do domínio. A senha é conferida no
   AD antes de aplicar e não é guardada em arquivo.
7. **Caddy:** aplica o `deploy/Caddyfile` com o domínio, valida, guarda o anterior e reinicia;
   se o serviço não subir ou a porta 443 não abrir, volta o anterior.
8. **Runner do GitHub Actions** como serviço, com as labels `self-hosted`, `windows` e
   `rsd-app`.

Depois do preparo:

- Preencher o `backend.env` (AD, segredo do JWT etc.) e reiniciar o serviço.
- Cadastrar os usuários, depois do primeiro deploy:
  `.\deploy\add-user.ps1 -Username <usuário> -DisplayName '<nome>' -Role ADMIN|OPERATOR|VIEWER`.
- Conferir as permissões do banco: `.\deploy\check-db-grants.ps1`.

## 3. Pipeline e deploy automático

Todo push na `main` (que só recebe código por pull request da `dev`) roda o CI e, se o backend
e o frontend passarem, o job `deploy` no runner do servidor, que chama `deploy/deploy.ps1`:

```mermaid
flowchart LR
    push["push na main"] --> ci["CI: testes, cobertura e build<br/>(backend e frontend)"]
    ci --> build["Passo 1: versão nova em releases<br/>npm ci, prisma generate, nest build<br/>+ frontend do CI"]
    build --> dump["Passo 2: pg_dump do banco"]
    dump --> mig["Passo 3: prisma migrate deploy<br/>+ confere permissões do rsd_app"]
    mig --> prune["Passo 4: npm prune --omit=dev"]
    prune --> swap["Passo 5: para o serviço, troca a junção<br/>current, inicia, health check"]
    swap -->|ok| site["Passo 6: confere o site pelo Caddy (aviso)"]
    swap -->|falhou| rb["rollback automático<br/>para a versão anterior"]
    site --> clean["Passo 7: guarda 5 versões e 10 backups"]
```

1. **Versão nova** em `C:\rsd\app\releases\<data>-<sha7>`. O backend é compilado no próprio
   Windows (o motor do Prisma precisa ser o do Windows); o frontend é o build que passou nos
   testes do CI.
2. **Backup** do banco (`pg_dump`) em `C:\rsd\data\backups`.
3. **Migrações.** Se falharem, o deploy para e a versão no ar continua a mesma. Depois, confere
   as permissões do `rsd_app` em todas as tabelas; se faltar alguma, para.
4. **Só dependências de produção:** `npm prune --omit=dev`, conferindo que o cliente do Prisma,
   o Nest e o agente continuam lá. Se falhar, para antes da troca.
5. **Troca:** para o serviço, aponta `C:\rsd\app\current` (uma junção) para a versão nova,
   inicia e espera o `http://127.0.0.1:3000/health` responder em até 60 s. Se não responder,
   **rollback automático** do código para a versão anterior.
6. **Site pelo Caddy:** só aviso; quem decide o rollback é o health check do backend.
7. **Limpeza:** ficam as últimas 5 versões e os últimos 10 backups de deploy. A pasta de
   instaladores e o Caddyfile nunca são tocados pelo deploy.

## 4. Rollback manual

```powershell
.\deploy\rollback.ps1              # volta para a versão anterior
.\deploy\rollback.ps1 -To <sha>    # volta para a versão de um commit (entre as guardadas)
```

O rollback troca só o código. O banco não é desfeito: por isso as migrações só acrescentam
(nada é removido ou renomeado). Para restaurar o banco de um backup, há o passo a passo com
`pg_restore` no README.

## 5. Pré-requisitos de rede nas estações

| Porta | Para quê | De onde |
|---|---|---|
| **5985** (WinRM HTTP) | abrir a sessão remota e executar | **só do servidor do RSD** |
| **445** (SMB) | copiar o instalador para o compartilhamento administrativo (`C$`) | **só do servidor do RSD** |

- Liberadas por GPO na organização, nunca para a internet.
- A conta de serviço das implantações precisa ser administradora local das estações (por GPO).
- Sem a porta 445, a cópia falha com "The network path was not found". Isso aconteceu no
  ambiente de demonstração e virou pré-requisito documentado.
- O servidor do RSD precisa de saída para o AD (LDAPS 636) e, se o New Relic for usado, para
  o coletor do New Relic (443).

## 6. Variáveis de ambiente

Sem valores; os segredos só existem no `backend.env` do servidor. Os padrões citados são os
do código.

**Banco e servidor**

| Variável | Para quê |
|---|---|
| `DATABASE_URL` | conexão com o PostgreSQL (papel `rsd_app` em produção) |
| `HOST` / `PORT` | onde o backend escuta (padrão `127.0.0.1` e `3000`) |
| `HTTP_REQUEST_TIMEOUT_MINUTES` | tempo máximo de uma requisição (padrão 30, de 1 a 120) |

**Autenticação e AD**

| Variável | Para quê |
|---|---|
| `JWT_SECRET` | segredo do token (obrigatório, no mínimo 32 caracteres) |
| `JWT_EXPIRES_IN` | duração da sessão (padrão 8 h) |
| `LDAP_URL` | endereço do AD (`ldaps://` em produção) |
| `LDAP_BIND_DN_TEMPLATE` | como montar o usuário do login (ex.: UPN com o domínio) |
| `LDAP_SEARCH_BIND_DN` / `LDAP_SEARCH_BIND_PASSWORD` | conta de serviço de leitura dos computadores |
| `LDAP_COMPUTER_BASE_DN` / `LDAP_COMPUTER_FILTER` / `LDAP_COMPUTER_OS_ATTRIBUTE` | onde e como procurar os computadores |
| `MACHINE_SYNC_INTERVAL_MINUTES` | sincronização automática com o AD (padrão 60; 0 desliga) |

**Instaladores e implantações**

| Variável | Para quê |
|---|---|
| `INSTALLER_STORAGE_DIR` | pasta dos instaladores (caminho do Windows entre aspas simples) |
| `INSTALLER_MAX_SIZE_MB` | tamanho máximo do instalador (padrão 500, teto 2000) |
| `WINRM_USERNAME` / `WINRM_PASSWORD` | só para ambiente de teste; em branco, usa a identidade do serviço |
| `MACHINE_REACHABILITY_INTERVAL_MINUTES` | verificação da porta 5985 (padrão 15; 0 desliga) |
| `DEPLOYMENT_INSTALL_TIMEOUT_MINUTES` | tempo máximo de uma instalação (padrão 30, teto 240) |
| `DEPLOYMENT_MAX_PARALLEL` | máquinas ao mesmo tempo (padrão 10, teto 20) |
| `DEPLOYMENT_MAX_MACHINES` | máquinas por implantação (padrão 50, de 1 a 500) |
| `DEPLOYMENT_ALLOW_VENDOR_UNINSTALL` | liga a desinstalação pelo comando do fabricante (padrão desligada) |

**Observabilidade**

| Variável | Para quê |
|---|---|
| `NEW_RELIC_LICENSE_KEY` | chave de ingestão; vazia = sem o agente |
| `NEW_RELIC_ENABLED` | `false` desliga o agente mesmo com a chave |
| `SECURITY_EVENTS_INCLUDE_PII` | usuário e IP em texto nos logs (padrão `false`) |

Fora do `.env`, no ambiente do serviço: `NODE_EXTRA_CA_CERTS`, o arquivo PEM da CA do AD (o
preparo do servidor configura quando o arquivo existe). No frontend: `VITE_API_URL`.
