# Roadmap

## Prioridade alta

1. **Piloto numa rede real** medindo os KPIs do RFC que dependem de uso: tempo de instalação,
   taxa de sucesso e intervenções manuais.
2. **Hardware da máquina no painel** (IP, CPU, memória, disco), por uma consulta sob demanda
   (`Get-ComputerInfo`), completando o RF12.
3. **Pacotes grandes** (suítes de escritório e de engenharia), que exigem tempo limite maior,
   pré-requisitos e, talvez, cópia a partir de um repositório na própria rede.

## Depois

- **Agendamento de implantações** (depende de levar a fila para o banco).
- **Tela de gestão de usuários** e **revogação de sessão** (token curto com renovação),
  atendendo também a expiração por inatividade (FA05).
- **Notificações** (e-mail ou Teams) ao fim de uma implantação.
- **Alerta de muitas tentativas de login erradas**, a partir dos eventos de segurança.
- **WinRM por HTTPS** (porta 5986).
- **Scripts assinados** e verificação da assinatura dos instaladores antes de executar.
- **Backup agendado** do banco e da pasta de instaladores.
- **Retenção de dados** (LGPD), definida com a TI.
- **Qualidade:** ESLint, um Error Boundary no frontend e teste registrado no Firefox e no Edge.
- **Busca por software em todas as máquinas** ("em quais máquinas está o X?"), guardando o
  inventário item a item.
- **Desinstalação de EXE** sem depender do comando do fabricante, por família de instalador.
- **Agente nas estações**, que eliminaria a cópia a partir do servidor e permitiria saber se a
  máquina está ligada.

## Fora do escopo, por decisão do RFC

- Execução de **scripts PowerShell arbitrários** (o sistema só executa os comandos fixos de
  instalação e desinstalação).
- **Wake-on-LAN** (ligar máquinas pela rede).
- **Gestão de servidores** (o foco são as estações).
- **Monitoramento de uso** (CPU e memória em tempo real).
- Gestão de usuários e de permissões finas (seção 2.6 do RFC) ficou fora da versão 1.0; está
  acima como evolução.
