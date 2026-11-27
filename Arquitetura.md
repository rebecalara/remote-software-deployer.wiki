# Arquitetura

Os diagramas seguem os níveis do modelo C4 (contexto, contêineres e componentes), desenhados
com `flowchart` do mermaid.

## Nível 1 — Contexto

```mermaid
flowchart TB
    tecnico["Técnico de TI<br/>(Administrador, Operador ou Leitor)"]
    rsd["Remote Software Deployer<br/>implanta e desinstala software<br/>nas estações Windows"]
    ad["Active Directory<br/>contas de usuário e<br/>computadores (OUs)"]
    estacoes["Estações Windows<br/>WinRM 5985 e SMB 445"]
    nr["New Relic<br/>APM, logs e alertas"]
    gh["GitHub<br/>código, CI e deploy"]

    tecnico -- "usa pelo navegador (HTTPS)" --> rsd
    rsd -- "login (bind) e lista de computadores (LDAPS)" --> ad
    rsd -- "copia, confere e instala (SMB + WinRM)" --> estacoes
    rsd -. "telemetria opcional" .-> nr
    gh -- "deploy automático da main" --> rsd
```

O RSD não instala nada nas estações de antemão: usa o WinRM e o compartilhamento
administrativo que o Windows já tem, liberados só para o servidor do RSD.

## Nível 2 — Contêineres

```mermaid
flowchart TB
    browser["Navegador<br/>SPA React + Vite"]

    subgraph servidor["Servidor do RSD (Windows Server)"]
        caddy["Caddy<br/>HTTPS (Let's Encrypt), CSP,<br/>arquivos do frontend,<br/>/api para o backend"]
        backend["Backend NestJS (Node 22)<br/>serviço Windows rsd-backend<br/>escuta só em 127.0.0.1:3000"]
        pg[("PostgreSQL<br/>banco rsd")]
        pasta[("Pasta de instaladores<br/>C:\rsd\data\installers")]
        ps["powershell.exe 5.1<br/>scripts fixos e versionados"]
        runner["Runner do GitHub Actions<br/>(conta local sem administração)"]
    end

    ad["Active Directory"]
    est["Estações Windows"]
    nr["New Relic"]

    browser -- "HTTPS 443" --> caddy
    caddy -- "HTTP local" --> backend
    backend -- "Prisma (papel rsd_app)" --> pg
    backend -- "stream do upload, SHA-256" --> pasta
    backend -- "LDAPS 636" --> ad
    backend -- "processo filho, JSON pela entrada padrão" --> ps
    ps -- "WinRM 5985 e SMB 445" --> est
    backend -. "agente newrelic" .-> nr
    runner -- "deploy.ps1: build, migrações, troca da versão" --> backend
```

- O backend não é alcançável pela rede: só o Caddy, na mesma máquina, fala com ele.
- O frontend é servido pelo Caddy a partir da versão no ar (`C:\rsd\app\current\frontend`).
- Os scripts PowerShell são fixos e versionados; os parâmetros chegam pela entrada padrão em
  JSON, nunca pela linha de comando.

## Ambiente de demonstração (Azure)

```mermaid
flowchart LR
    internet["Internet"]
    subgraph vnet["Rede virtual privada na Azure"]
        app["Servidor da aplicação<br/>Windows Server 2022<br/>Caddy, backend, PostgreSQL 18,<br/>runner do GitHub"]
        dc["Controlador de domínio fictício<br/>rsd-demo.local, com CA própria para LDAPS"]
        est["Estação de teste<br/>Windows"]
    end
    internet -- "HTTPS 443 (e 80 para o certificado)" --> app
    app -- "LDAPS 636" --> dc
    app -- "WinRM 5985 e SMB 445" --> est
```

- São três VMs Windows Server 2022. Só o servidor da aplicação tem IP público, com as portas
  80 e 443 abertas; o acesso administrativo (RDP) é restrito a um endereço. O controlador de
  domínio e a estação não têm IP público.
- A cota da assinatura de estudante não comporta mais VMs. Por isso, duas máquinas existem
  só no AD ("máquinas de papel"): servem para demonstrar o status Parcial, porque falham na
  conexão.
- Numa organização, o servidor do RSD fica na rede interna, junto das estações, e o WinRM e
  o SMB das estações nunca são expostos à internet.

## Nível 3 — Componentes do backend

```mermaid
flowchart LR
    subgraph auth["AuthModule"]
        authc["AuthController<br/>POST /auth/login"]
        auths["AuthService<br/>bind LDAP, emite JWT"]
        guards["JwtAuthGuard e RolesGuard"]
        limiter["LoginRateLimiter<br/>5 tentativas / 15 min por IP"]
    end
    subgraph machines["MachinesModule"]
        machc["MachinesController"]
        sync["MachineSync + agendador<br/>(AD a cada 60 min)"]
        reach["Reachability + agendador<br/>(porta 5985 a cada 15 min)"]
    end
    subgraph software["SoftwareModule"]
        swc["SoftwareController"]
        sws["SoftwareService<br/>regras do catálogo"]
        storage["InstallerStorageService<br/>grava, confere cabeçalho e SHA-256"]
    end
    subgraph deploy["DeploymentsModule"]
        depc["DeploymentsController"]
        deps["DeploymentsService<br/>validação, trava contra duplicada"]
        runner["DeploymentRunner + TargetQueue<br/>10 em paralelo, trava por máquina"]
        exec["PowerShellExecutor<br/>powershell.exe + scripts"]
    end
    subgraph inv["InventoryModule"]
        invc["InventoryController"]
        invs["InventoryService<br/>consulta ao vivo, só leitura"]
    end
    dash["DashboardModule"]
    obs["Observability<br/>AppLogger, redact, eventos de segurança"]
    ldap["LdapService"]
    prisma["PrismaService"]

    authc --> auths --> ldap
    authc --> limiter
    machc --> sync --> ldap
    machc --> reach
    swc --> sws --> storage
    depc --> deps --> runner --> exec
    invc --> invs --> exec
    runner -- "depois de implantar" --> invs
    sws --> prisma
    deps --> prisma
    runner --> prisma
    invs --> prisma
    dash --> prisma
    sync --> prisma
    obs -.- authc
    obs -.- depc
```

Todo controller, exceto o login e o `/health`, passa pelo `JwtAuthGuard` (token) e pelo
`RolesGuard` (perfil). Os eventos de segurança e os logs passam pelo módulo de
observabilidade, que mascara segredos antes de enviar ao New Relic.

## Caminho de uma implantação: do clique à estação

```mermaid
sequenceDiagram
    autonumber
    participant U as Técnico (navegador)
    participant C as Caddy
    participant API as DeploymentsController
    participant S as DeploymentsService
    participant DB as PostgreSQL
    participant Q as TargetQueue / Runner
    participant P as powershell.exe (deploy-target.ps1)
    participant E as Estação

    U->>C: POST /api/deployments (token JWT)
    C->>API: POST /deployments
    API->>API: token (JwtAuthGuard), perfil ADMIN/OPERATOR (RolesGuard), corpo validado
    API->>S: create(...)
    S->>DB: trava do banco (advisory lock) e recusa duplicada (409)
    S->>DB: confere software ativo, instalador, máquinas no AD
    S->>DB: cria a implantação e as máquinas como PENDING
    S-->>U: 201, responde na hora
    S->>Q: enfileira as máquinas (até 10 ao mesmo tempo, uma por máquina)
    Q->>P: inicia o processo, parâmetros em JSON pela entrada padrão
    P->>E: DNS e teste da porta 5985
    P->>E: abre sessão WinRM (Kerberos/NTLM)
    P->>E: cria a pasta temporária em ProgramData, com ACL só de SYSTEM e Administradores
    P->>E: copia o instalador pelo compartilhamento administrativo (SMB 445)
    P->>E: confere o SHA-256 na própria estação (se não bater, não executa)
    P->>E: MSI: confere se já está instalado (ProductCode)
    P->>E: executa (msiexec /i ... /qn /norestart ... REBOOT=ReallySuppress)
    P->>E: apaga a pasta temporária
    P-->>Q: um evento JSON por linha (fase, mensagem, código de saída)
    Q->>DB: grava os logs, o status e o código de saída da máquina
    Q->>DB: fecha a implantação quando nenhuma máquina está pendente
    loop a cada 3 s enquanto houver máquina em andamento
        U->>C: GET /api/deployments/:id
    end
```

Depois que uma máquina termina, o sistema refaz o inventário dela em segundo plano. Os
códigos de saída 0, 3010 (reinício pendente) e 1641 contam como sucesso; o sistema nunca
reinicia a máquina.
