# Remote Software Deployer (RSD)

[![CI](https://github.com/rebecalara/remote-software-deployer/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/rebecalara/remote-software-deployer/actions/workflows/ci.yml)
[![Quality Gate](https://sonarcloud.io/api/project_badges/measure?project=rebecalara_remote-software-deployer&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=rebecalara_remote-software-deployer)
[![Cobertura](https://sonarcloud.io/api/project_badges/measure?project=rebecalara_remote-software-deployer&metric=coverage)](https://sonarcloud.io/summary/overall?id=rebecalara_remote-software-deployer)

Aplicação web para **instalar e desinstalar software em estações Windows de uma rede
corporativa, a partir de um só lugar**. As máquinas vêm do Active Directory (AD); a instalação
é feita pelo WinRM/PowerShell, sem agente nas estações. Trabalho de Conclusão de Curso em
Engenharia de Software de Rebeca Lara de Souza.

**Demonstração:** <https://rsd-demo-rebeca.chilecentral.cloudapp.azure.com> — ambiente na
Azure com um AD fictício (`rsd-demo.local`) e máquinas de teste. Os dados são fictícios.

**Código:** <https://github.com/rebecalara/remote-software-deployer>

![Dashboard](https://github.com/rebecalara/remote-software-deployer/raw/main/docs/img/02-dashboard.png)

## O problema

A ideia nasceu de uma necessidade da equipe de TI de uma prefeitura: instalar um programa em
muitas estações é um trabalho manual, máquina a máquina, ou depende de ferramentas pagas. O
técnico precisa saber quais máquinas existem, chegar a cada uma, copiar o instalador, rodar
com os parâmetros certos e anotar o resultado.

O RSD junta esse trabalho numa tela:

1. **Máquinas** sincronizadas com o AD, com o setor (OU) e se a porta do WinRM responde.
2. **Catálogo** de instaladores MSI e EXE, com o SHA-256 calculado pelo servidor.
3. **Nova Implantação** em 3 passos: máquinas, software e revisão do comando exato.
4. **Monitoramento** da fase de cada máquina, atualizado a cada 3 s, e **Histórico** com
   filtros, log por máquina e exportação em CSV.
5. **Inventário** do software instalado em cada máquina, consultado ao vivo, e
   desinstalação a partir dele.

Quem usa: técnicos de TI autenticados com a própria conta de rede (perfis Administrador,
Operador e Leitor). O sistema nunca guarda senha.

## Mapa da Wiki

| Página | Para quem | Conteúdo |
|---|---|---|
| [Arquitetura](Arquitetura) | banca, TI | C4 (contexto, contêineres, componentes) e o caminho de uma implantação |
| [Requisitos e Histórias](Requisitos-e-Historias) | banca | RF, RNF e RN do RFC, histórias de usuário e casos de uso |
| [Rastreabilidade do RFC](Rastreabilidade-do-RFC) | banca | o que foi entregue, o que mudou e por quê |
| [Decisões de Arquitetura](Decisoes-de-Arquitetura) | banca, TI | contexto, decisão, alternativas e consequências |
| [Modelo de Dados](Modelo-de-Dados) | TI | diagrama ER e regras do banco |
| [API](API) | TI | todas as rotas, perfis e erros |
| [Instalação e Deploy](Instalacao-e-Deploy) | TI | rodar local, preparar o servidor, pipeline, rollback, rede |
| [CI/CD e Qualidade](CI-CD-e-Qualidade) | banca, TI | pipeline, SonarCloud, cobertura, regras da `main` |
| [Segurança e LGPD](Seguranca-e-LGPD) | banca, TI | autenticação, proteções, segredos, pseudonimização |
| [Observabilidade](Observabilidade) | TI | New Relic, monitor, alertas e o que foi corrigido |
| [Desempenho e Limites](Desempenho-e-Limites) | banca, TI | números medidos e limites configuráveis |
| [Guia de Uso](Guia-de-Uso) | usuários | cada tela, com imagens |
| [Roadmap](Roadmap) | banca | próximos passos e o que ficou fora do escopo |

## Stack

React 19 + Vite 7 + Tailwind 4 (frontend) · NestJS 11 + Prisma 5.22 + PostgreSQL (backend) ·
Active Directory por LDAP/LDAPS · WinRM/PowerShell 5.1 · Caddy (HTTPS) · GitHub Actions,
SonarCloud e New Relic.
