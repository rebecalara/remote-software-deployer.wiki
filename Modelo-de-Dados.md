# Modelo de Dados

PostgreSQL, com o schema em `backend/prisma/schema.prisma` e as migrações em
`backend/prisma/migrations`. O diagrama abaixo foi feito a partir do schema.

## Diagrama ER

```mermaid
erDiagram
    User ||--o{ Deployment : "pede"
    User ||--o{ Software : "cadastra ou altera"
    User ||--o{ MachineInventory : "consulta"
    Software |o--o{ Deployment : "é implantado em"
    Deployment ||--|{ DeploymentTarget : "tem uma linha por máquina"
    Machine ||--o{ DeploymentTarget : "recebe"
    Machine ||--o| MachineInventory : "tem a última foto"
    DeploymentTarget ||--o{ DeploymentLog : "registra os passos"

    User {
        String id PK
        String username UK "sempre em minúsculas (CHECK)"
        String displayName
        String email "opcional"
        UserRole role "ADMIN, OPERATOR, VIEWER"
        DateTime createdAt
    }
    Machine {
        String id PK
        String hostname UK
        String operatingSystem "do AD"
        String department "primeira OU do DN"
        MachineStatus status "ONLINE = respondeu no WinRM"
        DateTime statusCheckedAt
        DateTime lastSync "última vez que o AD a confirmou"
        String ipAddress "não preenchido (o AD não fornece)"
    }
    MachineInventory {
        String machineId PK, FK
        DateTime collectedAt
        String collectedById FK
        Json items "lista do registro do Windows"
    }
    Software {
        String id PK
        String name "único junto com version"
        String version
        String vendor
        InstallType installType "MSI ou EXE"
        StringArray installArgs "tokens, nunca uma linha de comando"
        Boolean active
        String installerFileName UK "uuid.msi ou uuid.exe"
        String installerOriginalName
        Int installerSizeBytes
        String installerSha256 "calculado pelo servidor"
        DateTime installerUploadedAt
        String msiProductCode "lido do MSI no envio"
        String createdById FK
        String updatedById FK
        DateTime createdAt
        DateTime updatedAt
    }
    Deployment {
        String id PK
        String name
        String userId FK
        String softwareId FK "opcional"
        DeploymentStatus status
        DeploymentAction action "INSTALL ou UNINSTALL"
        DateTime createdAt
        DateTime startedAt
        DateTime finishedAt
        String productCode "desinstalação: cópia do produto"
        String productName
        String productVersion
        String productPublisher
        String uninstallKey "comando do fabricante"
        String uninstallArch "64 ou 32"
        String uninstallCommand
    }
    DeploymentTarget {
        String id PK
        String deploymentId FK
        String machineId FK
        DeploymentStatus status
        DateTime startedAt
        DateTime finishedAt
        Int exitCode "nulo se nada foi executado"
    }
    DeploymentLog {
        String id PK
        String deploymentTargetId FK
        DateTime timestamp
        LogLevel level "DEBUG, INFO, WARN, ERROR"
        String message
    }
```

`DeploymentStatus` vale `PENDING`, `RUNNING`, `SUCCEEDED`, `FAILED` ou `CANCELLED`. O
"Parcial" das telas não é gravado: é calculado na leitura (`FAILED` com alguma máquina
concluída).

## Regras no próprio banco

**Únicos**
- `User.username`, `Machine.hostname` e `Software.installerFileName`.
- `Software (name, version)`: não há dois cadastros da mesma versão.
- `DeploymentTarget (deploymentId, machineId)`: uma máquina aparece uma vez por implantação.

**CHECK** (escritos à mão nas migrações, porque o Prisma 5.22 não os declara)
- `User_username_lowercase_check`: `username = lower(username)`. O login converte o que foi
  digitado para minúsculas antes de procurar.
- `Deployment_software_or_product_check`: toda implantação tem um software do catálogo **ou**
  é uma desinstalação com ProductCode **ou** uma desinstalação com a chave e o comando do
  fabricante.
- `Deployment_uninstall_arch_check`: `uninstallArch` é nulo, `'64'` ou `'32'`.

**Chaves estrangeiras e exclusão**
- Implantação → máquinas → logs: `CASCADE`. Não existe rota que apague implantações; o
  histórico só muda pela execução e pelo cancelamento.
- Implantação → software, e máquina-alvo → máquina: `RESTRICT`. Um software já implantado
  não pode ser apagado (a tela orienta a desativar).
- Software e inventário → usuário: `RESTRICT`, para não perder o rastro de quem fez.
- Inventário → máquina: `CASCADE` (é só uma foto da máquina).

**Índices de consulta**, escolhidos pelo plano de execução com 100 e 200 mil implantações:
`Deployment (createdAt, id)`, `Deployment (finishedAt)`, `Deployment (action)` e
`DeploymentTarget (status)`, além dos de chave estrangeira.

## Papéis do banco

O script de preparo do servidor cria dois papéis, com senhas geradas no próprio servidor:

| Papel | Para quê | Onde fica a credencial | Pode |
|---|---|---|---|
| `rsd_owner` | migrações, no deploy | `C:\rsd\config\deploy.env`, legível só pelo runner e pelos administradores | dono do banco e do schema; cria e altera tabelas |
| `rsd_app` | backend em execução | `C:\rsd\config\backend.env`, legível só pela conta do serviço e pelos administradores | só `SELECT`, `INSERT`, `UPDATE` e `DELETE` nas tabelas e uso das sequências |

As permissões do `rsd_app` valem também para as tabelas que as migrações criarem depois
(`ALTER DEFAULT PRIVILEGES`). Todo deploy confere essas permissões depois da migração e antes
de trocar a versão; se faltar alguma, para. O script `deploy/check-db-grants.ps1` prova, como
`rsd_app` e numa transação desfeita, que ele lê e grava em todas as tabelas.

Antes de cada migração, o deploy faz um `pg_dump`. As migrações só acrescentam (nada é
removido ou renomeado), para que um rollback do código continue funcionando com o banco já
migrado.
