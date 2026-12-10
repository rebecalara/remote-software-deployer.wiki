# Desempenho e Limites

Números medidos durante o desenvolvimento, com o sistema de verdade e dados de teste. Valem
como ordem de grandeza: dependem da máquina e da rede.

## Telas com muitas máquinas (1000 máquinas fictícias, Edge, 1440 px)

| Ação | Tela de Máquinas | Nova Implantação (passo 1) |
|---|---|---|
| Cada tecla na busca | 7 a 16 ms | 2 a 11 ms |
| Lista atualizada depois da busca | 11 a 38 ms | 4 a 25 ms |
| "Selecionar todas" (1000) | 104 ms | 100 ms |
| Abrir a tela | 293 ms | 477 ms |

Antes da otimização, cada tecla travava a tela por 350 a 610 ms. A correção, sem dependência
nova: busca com `useDeferredValue`, linhas memorizadas e paginação na própria tela (100 por
página); "selecionar todas" continua valendo para todas as máquinas filtradas.

## Histórico com volume (PostgreSQL, numa transação desfeita)

| Consulta | 50 mil implantações | 100 mil | 200 mil |
|---|---|---|---|
| Lista, filtros e contagem | 20 a 92 ms | — | até 180 ms |
| Filtro "Falhou" (versão inicial, `NOT IN`) | 86 ms | **mais de 20 s** | **mais de 20 s** |
| Filtro "Falhou" (corrigido) | — | 333 ms | 494 ms |

O filtro "Falhou" ("nenhuma máquina concluída") virava um `NOT IN` com subconsulta que o
PostgreSQL conferia linha a linha. A correção restringe a subconsulta às implantações com
falha. Depois, quatro índices escolhidos pelo plano de execução (`EXPLAIN`) foram aplicados
(migração `20261125141736_indices_historico`). O RNF03 (resposta abaixo de 5 s) e o KPI de
resposta média abaixo de 3 s ficam atendidos com folga.

## Implantação

| Medida | Resultado |
|---|---|
| Instalação do 7-Zip (MSI, 1,9 MB) numa VM da Azure | 2 s, código 0 (de 2 a 5 s nas rodadas) |
| Cópia de 1,9 MB: SMB × `Copy-Item -ToSession` (WinRM) | 40 ms × 1,1 s |
| Cópia de 200 MB: SMB × `Copy-Item -ToSession` | 0,5 a 2,3 s × 15,4 a 15,7 s |
| Consulta de inventário numa VM | cerca de 4 s |
| Envio de instalador ao servidor (SHA-256 + gravação) | cerca de 8 ms por MB; 400 MB com +5 MB de memória (gravação em stream) |
| Leitura do ProductCode de um MSI no envio | custo fixo de cerca de 1 s (inicia o `powershell.exe`) |

## Verificação do WinRM

- Só testa se a porta 5985 aceita conexão (sem autenticação nem comando), com tempo limite de
  2 s e até 20 conexões ao mesmo tempo.
- No Windows, um nome que não existe no DNS leva cerca de 2,7 s para falhar. Para não travar o
  DNS do resto do backend (o Node tem só 4 threads para isso), a verificação faz no máximo 2
  consultas de DNS ao mesmo tempo. Com 15 nomes que não resolvem, a rodada leva cerca de 22 s,
  sem afetar o login.

## Limites configuráveis (variáveis de ambiente)

| Variável | Padrão | Faixa |
|---|---|---|
| `DEPLOYMENT_MAX_PARALLEL` (máquinas ao mesmo tempo) | 10 | até 20 |
| `DEPLOYMENT_MAX_MACHINES` (máquinas por implantação) | 50 | 1 a 500 |
| `DEPLOYMENT_INSTALL_TIMEOUT_MINUTES` (tempo de uma instalação) | 30 | até 240 |
| `INSTALLER_MAX_SIZE_MB` (tamanho do instalador) | 500 | até 2000 |
| `HTTP_REQUEST_TIMEOUT_MINUTES` (tempo de uma requisição, para envios lentos) | 30 | 1 a 120 |
| `MACHINE_SYNC_INTERVAL_MINUTES` (sincronização com o AD) | 60 | 5 a 1440; 0 desliga |
| `MACHINE_REACHABILITY_INTERVAL_MINUTES` (verificação do WinRM) | 15 | 5 a 1440; 0 desliga |
| `JWT_EXPIRES_IN` (duração da sessão) | 8 h | — |

Valor inválido volta ao padrão, com aviso no log.

## Limites fixos no código

| Limite | Valor |
|---|---|
| Tentativas de login por IP | 5 em 15 minutos |
| Consultas de inventário ao mesmo tempo no servidor | 5 |
| Linhas de log por máquina numa implantação | 500 |
| Linhas no CSV do Histórico | 10.000 |
| Itens por página do Histórico | 20 por padrão, até 100 |
| Atualização do Monitoramento | a cada 3 s, só enquanto houver algo em andamento |
| Corpo da requisição no Caddy | 600 MB |
| Tempo para o health check depois do deploy | 60 s |

## Limites de desenho

- **Banda:** cada máquina recebe uma cópia do instalador a partir do servidor. Dez máquinas
  com um instalador de 300 MB somam 3 GB saindo do servidor.
- **Um processo só:** a fila e as travas estão em memória. Com mais de uma instância do
  backend, teriam de ir para o banco.
- **KPI de 10 máquinas simultâneas:** atendido por desenho. No piloto de 30/11, 5 máquinas
  reais começaram no mesmo segundo e a implantação levou 22 s, o tempo da mais lenta; ainda
  falta medir com 10 ou mais.
