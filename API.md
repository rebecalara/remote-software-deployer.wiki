# API

API REST interna, usada só pelo frontend. Conferida contra os controllers em `backend/src`.

- **Endereço:** em produção, `https://<domínio>/api/...`. O Caddy tira o `/api` e encaminha
  para o backend em `127.0.0.1:3000`. No desenvolvimento, o proxy do Vite faz o mesmo.
- **Autenticação:** `Authorization: Bearer <token>`, obtido no `POST /auth/login`. Token JWT
  HS256, válido por 8 h (padrão). Sem token, ou com token inválido ou vencido: **401**.
- **Perfis:** "logado" = qualquer perfil (ADMIN, OPERATOR ou VIEWER). "Escrita" = ADMIN ou
  OPERATOR. Perfil sem permissão: **403**.
- **Erros:** o corpo segue o padrão do NestJS (`statusCode`, `error`, `message`). Erros de
  validação trazem `field`, o campo que causou o erro.
- **UUID:** os parâmetros `:id` são UUID; um valor que não é UUID responde 400.

## Saúde

| Método e caminho | Perfil | O que faz | Erros |
|---|---|---|---|
| `GET /health` | público | `{ "status": "ok" }` se o banco responde | 503 sem banco |

## Autenticação

| Método e caminho | Perfil | O que faz | Erros |
|---|---|---|---|
| `POST /auth/login` | público | Corpo `{ username, password }`. Bind no AD e procura do usuário no RSD; devolve `{ accessToken, user }` | 400 corpo inválido · 401 usuário ou senha inválidos (mesma mensagem para quem não tem cadastro) · 429 limite de 5 tentativas em 15 min por IP, com `Retry-After` · 503 AD indisponível (não conta como tentativa) |

## Dashboard

| Método e caminho | Perfil | O que faz |
|---|---|---|
| `GET /dashboard` | logado | Contadores (máquinas, acessíveis pelo WinRM, implantações ativas, concluídas, parciais e com falha nas últimas 24 h, taxas), atividade recente e status do sistema (banco, AD, implantação remota) |

## Máquinas

| Método e caminho | Perfil | O que faz | Erros |
|---|---|---|---|
| `GET /machines?search=` | logado | Lista as máquinas; `search` procura no nome, no sistema operacional e no setor | — |
| `POST /machines/sync` | escrita | Sincroniza agora com o AD e reinicia a contagem da sincronização automática | 409 já em andamento · 503 conta de serviço do LDAP não configurada ou AD indisponível |
| `GET /machines/sync/status` | logado | Andamento, último resultado, último erro e próxima sincronização | — |
| `POST /machines/reachability/check` | escrita | Inicia a verificação da porta 5985 de todas as máquinas presentes no AD; responde **202** na hora | 409 já em andamento · 503 verificação desligada neste servidor |
| `GET /machines/reachability/status` | logado | Andamento ("N de M"), último resultado e próxima rodada | — |

## Inventário

| Método e caminho | Perfil | O que faz | Erros |
|---|---|---|---|
| `GET /machines/:id/inventory` | logado | Última consulta guardada e se a consulta ao vivo está disponível | 404 |
| `POST /machines/:id/inventory` | escrita | Consulta ao vivo o software instalado (registro do Windows, só leitura) e guarda o resultado | 404 · 409 máquina fora do AD ou consulta já em andamento nela · 429 cinco consultas no servidor ao mesmo tempo · 502 a máquina não respondeu ou recusou (com o motivo) · 503 consulta indisponível neste servidor · 504 tempo esgotado |
| `POST /machines/inventory-summary` | escrita | Corpo `{ machineIds }`. Software das máquinas agrupado, quantas têm cada item e quais estão sem inventário ou com inventário antigo | 400 lista vazia ou acima do limite de máquinas · 404 máquina inexistente |

## Catálogo de software

| Método e caminho | Perfil | O que faz | Erros |
|---|---|---|---|
| `GET /software?includeInactive=true` | logado | Lista os softwares (ativos, ou todos) | — |
| `GET /software/installer-limits` | logado | `{ maxSizeBytes, storageAvailable }`: o limite de envio e se a pasta de instaladores está configurada | — |
| `GET /software/:id` | logado | Um software, com o instalador e a auditoria | 404 |
| `POST /software` | escrita | Cadastra nome, versão, fabricante, tipo (MSI/EXE) e argumentos | 400 campo inválido · 409 mesmo nome e versão |
| `PATCH /software/:id` | escrita | Altera os campos enviados | 400 · 404 · 409 versão, tipo, argumentos ou arquivo depois da primeira implantação, tipo depois do envio do instalador, ou nome e versão repetidos |
| `POST /software/:id/deactivate` | escrita | Tira de uso (continua no histórico) | 404 |
| `POST /software/:id/activate` | escrita | Volta ao uso | 404 |
| `PUT /software/:id/installer` | escrita | Corpo binário (`application/octet-stream`) e o nome original em `X-File-Name`. Grava em stream, confere o cabeçalho (MSI/EXE) e calcula o SHA-256 | 400 cabeçalho ou nome inválido · 404 · 409 software já implantado ou envio simultâneo · 413 acima do limite · 415 tipo de conteúdo errado · 503 pasta de instaladores indisponível · 507 disco cheio |
| `DELETE /software/:id` | escrita | Apaga um software nunca implantado e o arquivo dele | 404 · 409 já implantado (desative em vez de apagar) |

## Implantações

| Método e caminho | Perfil | O que faz | Erros |
|---|---|---|---|
| `GET /deployments` | logado | Lista paginada (`page`, `pageSize` até 100) com filtros `status` (inclusive `PARTIAL`), `action`, `softwareId` (`none` = fora do catálogo), `machine`, `from`, `to`, `state=active\|finished`, `finishedFrom` e `mine=true` (o usuário vem do token) | 400 filtro inválido, com o campo |
| `GET /deployments/summary` | logado | Contadores do Monitoramento | — |
| `GET /deployments/limits` | logado | `{ maxMachines }` | — |
| `GET /deployments/export` | logado | CSV (UTF-8 com BOM, `;`) com os mesmos filtros da lista, uma linha por máquina | 400 filtro inválido ou mais de 10.000 linhas |
| `GET /deployments/:id` | logado | A implantação, com cada máquina: status, horários, código de saída e o último passo | 404 |
| `GET /deployments/:id/targets/:targetId/logs` | logado | Todos os passos de uma máquina, em ordem | 404 |
| `POST /deployments` | escrita | Cria e enfileira; responde **201** na hora, com as máquinas pendentes. Corpo: `machineIds`, `action` (`INSTALL` ou `UNINSTALL`) e um entre `softwareId`, `productCode` (desinstalação de MSI do inventário) e `programId` (desinstalação pelo comando do fabricante) | 400 corpo inválido, máquina inexistente ou acima do limite de máquinas · 404 software inexistente · 409 software desativado ou sem instalador, máquina fora do AD, implantação igual em andamento, produto fora do inventário das máquinas, desinstalação de EXE, comando do fabricante desligado ou recusado · 503 implantação indisponível neste servidor ou pasta de instaladores ausente |
| `POST /deployments/:id/cancel` | escrita | Cancela as máquinas ainda na fila; as que estão executando terminam | 404 · 409 já terminou ou só restam máquinas em execução |

## Observações

- Algumas rotas fixas (`installer-limits`, `summary`, `limits`, `export`) são declaradas antes
  de `:id` no controller; um teste trava essa ordem.
- O envio do instalador recusado responde e descarta o resto do corpo (até 2× o limite), para
  o navegador conseguir ler a mensagem de erro.
- Nenhuma rota edita ou apaga implantações, máquinas-alvo ou logs.
