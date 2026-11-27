# CI/CD e Qualidade

## Pipeline (`.github/workflows/ci.yml`)

Roda a cada push e pull request em `dev` e `main`, e também manualmente.

```mermaid
flowchart LR
    ev["push ou PR<br/>(dev, main)"] --> be["backend<br/>npm ci, prisma generate,<br/>testes com cobertura, build"]
    ev --> fe["frontend<br/>npm ci, testes com cobertura,<br/>build"]
    be --> sonar["sonar<br/>SonarCloud: análise estática<br/>e cobertura dos dois lados"]
    fe --> sonar
    be --> dep["deploy<br/>só em push na main<br/>runner self-hosted, environment production"]
    fe --> dep
```

| Job | Onde roda | O que faz |
|---|---|---|
| `backend` | Ubuntu 24.04, Node 22 | `npm ci`, `prisma generate`, testes com cobertura (Jest), build, `lcov.info` como artefato. No Linux, os testes que chamam o `powershell.exe` de verdade são pulados |
| `frontend` | Ubuntu 24.04, Node 22 | `npm ci`, testes com cobertura (Vitest), build; na `main`, guarda o build como artefato para o deploy |
| `sonar` | Ubuntu 24.04, depois dos dois | baixa os dois `lcov.info`, ajusta os caminhos e envia ao SonarCloud. Sem o token (pull request de fork), o job termina sem análise |
| `deploy` | runner self-hosted do servidor | só em push na `main`, depois do backend e do frontend; detalhes em [Instalação e Deploy](Instalacao-e-Deploy) |

- Permissões do workflow: só leitura do repositório (`contents: read`).
- As actions de terceiros são fixadas pelo SHA do commit, não pela tag.
- Uma execução nova na mesma branch cancela a anterior, **exceto na `main`**, para não cortar
  um deploy no meio.

## Regras da `main`

Configuradas no GitHub (ruleset da branch):

- não pode ser apagada nem receber push forçado;
- todo código entra por **pull request** (da `dev`); sem aprovação obrigatória, mas as
  conversas do PR precisam estar resolvidas;
- os checks **Backend** e **Frontend** precisam passar, com a branch atualizada;
- o environment `production` (que libera o deploy) só aceita a `main`.

O Quality Gate do SonarCloud aparece no PR e no badge, mas não bloqueia: a regra padrão pede
80% de cobertura no código novo, e o frontend está abaixo disso.

## SonarCloud

- Código analisado: `backend/src` e `frontend/src`.
- Testes (`*.spec.ts`, `*.test.ts(x)`) contam como teste, não como código.
- Ficam de fora: as migrações SQL (dialeto do PostgreSQL), os scripts PowerShell (o Sonar não
  analisa `.ps1`; eles têm testes próprios) e os utilitários de teste.
- Os apontamentos foram corrigidos (por exemplo, validação da sessão guardada no navegador,
  acessibilidade das dicas, ordenação com `localeCompare`), exceto um aceito com
  justificativa: o foco automático no campo de usuário do login.

## Cobertura e testes (27/11/2026)

| Parte | Testes | Cobertura de linhas |
|---|---|---|
| Backend (Jest) | 1187 testes em 53 suítes | **93,9%** |
| Frontend (Vitest + Testing Library) | 228 testes em 26 arquivos | **42,2%** |

O que os testes cobrem além do código TypeScript:

- **Scripts PowerShell** (`deploy/*.ps1` e `backend/scripts/*.ps1`): UTF-8 com BOM, sintaxe
  pelo parser do PowerShell, e cada parâmetro nomeado conferido contra a cmdlet real. As
  funções rodam no PowerShell de verdade numa pasta de teste.
- **Regras do deploy:** ordem dos passos, rollback, prune, permissões do banco, Caddyfile e CSP.
- **Rotas HTTP com o NestJS e JWT de verdade:** perfis, códigos de erro, eventos de segurança e
  o que iria para o New Relic.
- **Segredos:** nenhum arquivo do repositório tem uma chave no formato de license key do New
  Relic, e nenhum segredo chega ao New Relic nos testes do logger.

Mutações manuais (quebrar de propósito uma regra e ver o teste falhar) foram usadas para
conferir que os testes importantes de fato pegam o defeito.

## Dependências

- Versões de build fixadas em versão exata (TypeScript 5.8.3, Vite 7.3.8, Prisma 5.22.0,
  NestJS 11.2.9, agente do New Relic 14.12.0).
- Atualizações só com versões publicadas há pelo menos duas semanas.
- `npm audit --omit=dev` (dependências de produção) do backend: **0 alertas**. Os alertas
  restantes são de ferramentas de desenvolvimento (CLI do Nest, Jest), que o deploy tira da
  versão no ar com `npm prune --omit=dev`.
