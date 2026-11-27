# Requisitos e Histórias

Requisitos do RFC do projeto. A situação de cada um está em
[Rastreabilidade do RFC](Rastreabilidade-do-RFC).

## Requisitos funcionais (RF)

| RF | Requisito |
|---|---|
| RF01 | Autenticação com as credenciais institucionais (conta de rede) |
| RF02 | Visualizar as máquinas da rede |
| RF03 | Selecionar uma ou mais máquinas |
| RF04 | Cadastrar softwares |
| RF05 | Executar instalações remotas |
| RF06 | Acompanhar o status da instalação |
| RF07 | Consultar o histórico de instalações |
| RF08 | Inventário de software instalado por máquina |
| RF09 | Registrar o resultado da instalação |
| RF10 | Mensagens de sucesso e de falha |
| RF11 | Pesquisar e filtrar máquinas |
| RF12 | Informações detalhadas das máquinas |
| RF13 | Visualizar os logs de execução |

## Requisitos não funcionais (RNF)

| RNF | Requisito |
|---|---|
| RNF01 | Interface intuitiva |
| RNF02 | Autenticação segura |
| RNF03 | Tempo de resposta abaixo de 5 s |
| RNF04 | Logs das operações dos usuários |
| RNF05 | Integridade dos dados |
| RNF06 | Execução simultânea em várias máquinas |
| RNF07 | Arquitetura modular |
| RNF08 | Disponível no horário de trabalho da TI |
| RNF09 | Registros auditáveis |
| RNF10 | Compatível com navegadores modernos |

## Regras de negócio (RN)

| RN | Regra |
|---|---|
| RN01 | Só usuários autenticados acessam o sistema |
| RN02 | Só máquinas disponíveis recebem instalação |
| RN03 | Uma implantação exige pelo menos uma máquina e um software |
| RN04 | Toda instalação fica no histórico |
| RN05 | Cada instalação tem um resultado registrado |
| RN06 | As ações ficam registradas para auditoria |
| RN07 | Impedir instalação em máquina indisponível |
| RN08 | Só a equipe de TI autorizada executa instalações |

## Perfis

| Perfil | Pode |
|---|---|
| **Administrador** (ADMIN) | tudo |
| **Operador** (OPERATOR) | tudo o que o Administrador pode (sincronizar, verificar WinRM, catálogo, implantar, cancelar, consultar inventário) |
| **Leitor** (VIEWER) | só ler: máquinas, catálogo, monitoramento, histórico, inventário guardado e CSV |

O perfil vem da tabela de usuários do RSD. A senha é conferida no AD a cada login e nunca é
guardada. Não há tela de gestão de usuários: a TI cadastra cada pessoa com um script
(`deploy/add-user.ps1`).

## Histórias de usuário

### H1 — Entrar com a conta de rede (RF01, RNF02)
**Como** técnico de TI, **quero** entrar com o mesmo usuário e senha da rede, **para** não
ter mais uma senha para lembrar.

Critérios de aceite:
- Usuário e senha certos, e usuário cadastrado no RSD: entra no Dashboard.
- Senha errada, ou usuário sem cadastro: "Usuário ou senha inválidos." (a mesma mensagem nos
  dois casos).
- Seis tentativas do mesmo endereço em 15 minutos: 429, com o tempo de espera.
- AD fora do ar: 503, "Serviço de autenticação indisponível", sem contar como tentativa.
- Caps Lock ligado: aviso abaixo da senha.
- Sessão vencida: volta ao login com aviso e, depois de entrar, à página onde estava.

### H2 — Ver as máquinas da rede (RF02, RF11, RF12)
**Como** técnico, **quero** ver as máquinas do AD com o setor e se respondem no WinRM,
**para** escolher onde instalar.

Critérios de aceite:
- A lista vem do AD; sincroniza sozinha (padrão: a cada 60 min) e pelo botão "Sincronizar com
  o AD".
- A busca encontra por nome, sistema operacional e setor; há filtro por setor e por status.
- O status mostra se a porta 5985 respondeu na última verificação (padrão: a cada 15 min) ou
  "Sem resposta" / "Não verificado".
- Máquina que saiu do AD aparece marcada e não pode ser selecionada.

### H3 — Cadastrar um instalador (RF04)
**Como** operador, **quero** enviar um instalador MSI ou EXE com os argumentos silenciosos,
**para** reaproveitar nas implantações.

Critérios de aceite:
- O servidor calcula o SHA-256 e o tamanho; o arquivo nunca é devolvido.
- Arquivo com extensão ou cabeçalho que não bate com o tipo é recusado.
- Argumentos são tokens validados, um por linha; em MSI, só `NOME=valor`; `REBOOT` só aceita
  `ReallySuppress`.
- Depois da primeira implantação, versão, tipo, argumentos e arquivo ficam travados; para
  tirar de uso, desativa-se.

### H4 — Implantar em várias máquinas (RF03, RF05, RNF06)
**Como** operador, **quero** escolher as máquinas e o software e revisar o comando antes de
iniciar, **para** instalar sem ir a cada máquina.

Critérios de aceite:
- Três passos: Máquinas, Software, Revisar; o Revisar mostra o comando exato.
- No máximo 50 máquinas por implantação (configurável).
- Uma implantação igual em andamento na mesma máquina é recusada (409).
- Aviso, sem bloquear, para máquinas que não responderam no WinRM.
- A implantação começa na hora, em segundo plano, até 10 máquinas ao mesmo tempo.

### H5 — Acompanhar e cancelar (RF06, RF09, RF10, RF13)
**Como** operador, **quero** ver a fase de cada máquina e o log, **para** saber o que deu
errado sem ir até ela.

Critérios de aceite:
- A tela se atualiza a cada 3 s enquanto houver máquina em andamento.
- Cada máquina mostra a fase (conectando, copiando, conferindo o hash, instalando…), o
  status, o tempo e o código de saída.
- "Cancelar pendentes" cancela as que ainda estão na fila; as que já estão instalando
  terminam.
- Resultado misto aparece como **Parcial**.

### H6 — Consultar o histórico (RF07, RN04)
**Como** gestor de TI, **quero** filtrar as implantações por período, status, ação, software
e máquina e exportar em CSV, **para** prestar contas.

Critérios de aceite:
- Filtros e página ficam no endereço (dá para copiar o link).
- O CSV tem uma linha por máquina, com os mesmos filtros da tela, e é protegido contra
  fórmulas.

### H7 — Ver o que está instalado e desinstalar (RF08)
**Como** operador, **quero** consultar o software instalado numa máquina e desinstalar um
programa a partir dessa lista, **para** limpar uma estação sem acessá-la.

Critérios de aceite:
- A consulta é só leitura (registro do Windows), com data e quem consultou.
- MSI é desinstalado pelo ProductCode; outro programa só pelo comando silencioso que o próprio
  fabricante declarou, e só se a exceção estiver ligada no servidor.
- Produto fora do catálogo exige confirmação.

## Casos de uso principais

### UC01 — Autenticar
**Ator:** técnico de TI. **Pré-condição:** conta no AD e cadastro no RSD.

Fluxo principal: informa usuário e senha → o backend faz o bind no AD → procura o usuário no
RSD → emite o token (8 h) → abre o Dashboard.

Fluxos alternativos:
- **FA01 — credenciais inválidas:** 401 com mensagem genérica; a tentativa conta no limite.
- **Limite atingido:** 429 com `Retry-After`; o AD nem é consultado.
- **AD indisponível:** 503; a tentativa não conta.
- **FA05 — sessão expirada:** qualquer chamada com o token vencido responde 401; a tela volta
  ao login com aviso e, depois, à página anterior.

### UC02 — Implantar software
**Ator:** Administrador ou Operador. **Pré-condição:** software ativo com instalador; máquinas
presentes no AD.

Fluxo principal: seleciona as máquinas → escolhe o software → revisa o comando → inicia →
acompanha no Monitoramento até cada máquina terminar.

Fluxos alternativos:
- **FA02 — máquina indisponível:** se saiu do AD, a criação é recusada (409); se não responde
  no WinRM, a máquina falha na fase de conexão, antes de copiar ou executar qualquer coisa, e
  isso fica registrado.
- **FA03 — falha durante a instalação:** a máquina termina como "Falhou", com a fase, o motivo
  e o código de saída; se outras concluíram, a implantação fica "Parcial".
- **FA04 — software indisponível:** desativado ou sem instalador → 409 na criação; arquivo
  sumido da pasta na hora de executar → a máquina falha sem executar.
- **Duplicada:** a mesma implantação já em andamento na máquina → 409, com as máquinas.
- **Hash diferente na estação:** a cópia é recusada e nada é executado.
- **Já instalado (MSI):** nada é executado; a máquina conclui com o aviso.

### UC03 — Manter o catálogo
**Ator:** Administrador ou Operador.

Fluxo principal: cadastra nome, versão, tipo e argumentos → envia o arquivo → o servidor
confere o cabeçalho e calcula o SHA-256.

Fluxos alternativos: arquivo acima do limite (barrado na tela; 413 no servidor); nome e
versão repetidos (409); disco cheio (507); apagar um software já implantado (409, "desative em
vez de apagar").

### UC04 — Consultar inventário e desinstalar
**Ator:** Administrador ou Operador (o Leitor vê a última consulta guardada).

Fluxo principal: abre a máquina → "consultar de novo" → escolhe um programa → "Desinstalar" →
revisa → inicia.

Fluxos alternativos: máquina sem resposta (502/504, a consulta anterior continua); outra
consulta na mesma máquina (409); mais de 5 consultas no servidor ao mesmo tempo (429);
programa não estava instalado (a máquina conclui com o aviso, sem executar).

## Fluxos de negócio completos

1. Cadastrar software → enviar o instalador → implantar em várias máquinas → acompanhar →
   consultar no Histórico e exportar o CSV.
2. Consultar o inventário da máquina → desinstalar (MSI pelo ProductCode ou comando do
   fabricante) → o inventário é refeito.
3. Sincronizar com o AD → verificar o WinRM → filtrar e selecionar máquinas por setor.
4. Entrar com a conta do AD → perfil aplicado nas telas e na API → sessão expirada → volta à
   página onde estava.
