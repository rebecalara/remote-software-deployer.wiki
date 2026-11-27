# Observabilidade

O backend usa o agente do New Relic para Node.js (`newrelic` 14.12.0). O agente é
**opcional**: sem a chave (`NEW_RELIC_LICENSE_KEY`), nem é carregado, e o backend sobe
normalmente com um aviso. É o caso do desenvolvimento, do CI e dos testes.

## Como o agente entra

O arquivo `src/observability/instrument.ts` é o primeiro import do `main.ts`. Ele carrega o
`.env` e, só se houver a chave, o agente, antes do NestJS, do Express e do Prisma, que o agente
precisa instrumentar. A configuração fica em `backend/newrelic.js`, versionada e sem segredo,
conferida nos testes contra o schema do próprio agente.

## O que vai para o New Relic

| Dado | Como |
|---|---|
| **APM** | tempo das rotas, do banco (Prisma) e das chamadas externas; erros com o tipo e o stack |
| **Logs do backend** | cada linha do log do NestJS (`AppLogger`), já mascarada, ligada à requisição (`trace.id`) |
| **Eventos de segurança** | login (sucesso, falha, bloqueio, AD fora do ar), token recusado (vencido ou inválido), 403, implantação criada, cancelada e encerrada, mudanças no catálogo, com atributos consultáveis por NRQL |
| **Monitor sintético** | `GET /api/health` a cada 5 minutos, com alerta por e-mail |

Exemplo de consulta:

```sql
FROM Log SELECT count(*) WHERE security.event = 'auth.login' AND security.result = 'failure' FACET client.ip SINCE 1 day ago
```

## O que não vai

- **Segredos:** os valores do `JWT_SECRET`, da senha da conta do AD, da senha do WinRM, da
  chave do New Relic e da senha do banco viram `[REDACTED]` em qualquer log
  (`src/observability/redact.ts`), assim como URL de banco com senha, `Bearer …`, tokens JWT,
  `license_key=` em URL e campos `password`, `senha`, `token` e `secret`.
- **Cabeçalhos de credencial:** `Authorization`, `Cookie`, `Proxy-Authorization` e
  `Set-Cookie`, e os parâmetros das requisições.
- **Mensagem dos erros** (`strip_exception_messages`): o erro vai com o tipo e o stack; a
  mensagem vai pelo log mascarado.
- **Valores das consultas ao banco:** ofuscados; sem coleta de SQL lento.
- **Usuário e IP em texto:** com o padrão `SECURITY_EVENTS_INCLUDE_PII=false`, o usuário vira
  um hash e o IP, o prefixo /24 (ver [Segurança e LGPD](Seguranca-e-LGPD)).
- **Nada do navegador:** o agente de navegador não é usado, para não abrir a CSP a scripts de
  terceiros.

**401, 403 e 404 não contam como erro do APM** (`error_collector.ignore_status_codes`): são
respostas esperadas (sessão vencida, senha errada, perfil sem permissão). Os 401 e 403
continuam como eventos de segurança, e os 5xx continuam contando.

## Monitor e alerta

1. Monitor do tipo **Ping** (Availability) em
   `https://rsd-demo-rebeca.chilecentral.cloudapp.azure.com/api/health`, com a *validation
   string* `"status":"ok"` e o "Bypass HEAD request" ligado (o ping usa HEAD por padrão, sem
   corpo).
2. A cada 5 minutos, de um local. Sem banco, o `/health` responde 503, e o monitor também
   falha.
3. Política de alerta com condição sobre o monitor; destino por e-mail, ligado por um
   workflow. O alerta dispara depois de três falhas seguidas no mesmo local.

## O que a observabilidade encontrou e virou correção

| Achado | Correção |
|---|---|
| A aba de vulnerabilidades do New Relic mostrava 2 críticas (`handlebars`) e 1 alta (`picomatch`) que o `npm audit --omit=dev` não mostrava: eram dependências de desenvolvimento (Jest, CLI do Nest) indo ao ar junto com a versão | O deploy passou a rodar `npm prune --omit=dev` antes da troca, conferindo que o necessário continua lá; o `node_modules` caiu de 396 MB para 254 MB |
| Com a pseudonimização ligada, os eventos saíam com hash, mas um log comum do login ainda mostrava o usuário em texto | Usuário e IP pseudonimizados também nos logs comuns, com a mesma regra e o mesmo hash dos eventos |
| O padrão da pseudonimização era "mostrar em texto" | O padrão passou a ser `false`; só `"true"` mostra em texto |
| A taxa de erro do APM contava todo 401 (sessões vencidas no Monitoramento) | 401, 403 e 404 fora da taxa de erro |
| O script de auditoria de segredos dava "verde" sem ter lido o log principal, e a opção `audit_log` do agente 14.12.0 era ignorada | O script lê sempre o log do serviço, mostra os bytes lidos, conta os envios e responde "inconclusivo" se não houver nenhum; a conferência usa o log em `trace` |
