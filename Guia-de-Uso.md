# Guia de Uso

As imagens são do ambiente de demonstração, com dados fictícios. A regra das telas: o dado
fica na tela, e a explicação, na dica que aparece ao passar o mouse ou com o foco do teclado.

## Login

![Login](https://github.com/rebecalara/remote-software-deployer/raw/main/docs/img/01-login.png)

- Entre com o **mesmo usuário e senha da rede**. Maiúsculas no usuário não fazem diferença.
- Se o Caps Lock estiver ligado, aparece um aviso abaixo da senha.
- Depois de 5 tentativas erradas do mesmo endereço em 15 minutos, o login fica bloqueado pelo
  tempo indicado na mensagem.
- Se a sessão vencer (8 h), o sistema volta ao login com um aviso e, depois de entrar, à página
  onde você estava. Fechar a aba encerra a sessão.

## Dashboard

![Dashboard](https://github.com/rebecalara/remote-software-deployer/raw/main/docs/img/02-dashboard.png)

- **Cartões:** máquinas cadastradas, acessíveis pelo WinRM, implantações ativas, concluídas e
  com falha nas últimas 24 h (com as parciais e a taxa de falha).
- **Atividade recente:** implantações encerradas e softwares adicionados ao catálogo, com
  quem fez e quando.
- **Ações rápidas** e **Status do sistema:** banco de dados, AD/LDAP e se a implantação
  remota está configurada neste servidor.
- **Últimas implantações**, com a taxa de sucesso das últimas 24 h.

## Máquinas

![Máquinas](https://github.com/rebecalara/remote-software-deployer/raw/main/docs/img/03-maquinas.png)

- A lista vem do AD. **Sincronizar com o AD** busca de novo (também é automático, a cada
  60 min por padrão).
- **Verificar WinRM** testa se a porta 5985 de cada máquina responde (automático a cada 15
  min). "Sem resposta" não é erro: a máquina pode estar desligada.
- A busca procura no nome, no sistema operacional e no setor; há filtros por setor e por
  status.
- Máquina que não apareceu na última sincronização fica marcada como "Não encontrada no AD" e
  não pode ser selecionada.
- Marque as máquinas e use **Implantar software** para abrir a Nova Implantação com elas.

### Detalhes da máquina e software instalado

![Inventário](https://github.com/rebecalara/remote-software-deployer/raw/main/docs/img/09-inventario.png)

- Clique numa máquina para ver os detalhes: sistema, setor, status do WinRM e quando o AD a
  confirmou.
- **Software instalado** mostra a última consulta (data e quem consultou na dica). O botão de
  atualizar consulta de novo, ao vivo; a consulta só lê o registro do Windows.
- Programas MSI que estão no catálogo aparecem com o selo **No catálogo**. **Desinstalar**
  abre a Nova Implantação já no passo de revisão.

## Catálogo de Software

![Catálogo](https://github.com/rebecalara/remote-software-deployer/raw/main/docs/img/04-catalogo.png)

- **Adicionar software:** escolha o arquivo `.msi` ou `.exe` (o tipo segue a extensão), o
  nome, a versão, o fabricante e os argumentos de instalação, um por linha. Há modelos para os
  instaladores mais comuns.
- O servidor calcula o tamanho e o SHA-256; o arquivo muito grande é barrado antes de enviar.
- Depois da primeira implantação, só o nome e o fabricante podem mudar. Para tirar um
  software de uso, **desative**: ele continua no histórico. Só dá para apagar um software
  nunca implantado.
- Usuários com perfil Leitor veem o catálogo sem os botões de alteração.

## Nova Implantação

![Nova Implantação](https://github.com/rebecalara/remote-software-deployer/raw/main/docs/img/05-nova-instalacao-revisao.png)

Três passos:

1. **Máquinas:** marque uma ou mais (até 50 por padrão); "selecionar todas" respeita a busca.
2. **Software:** escolha **Instalar** (um software do catálogo) ou **Desinstalar**.
3. **Revisar:** confira as máquinas, o software e o aviso ("Executa como administrador. As
   máquinas nunca são reiniciadas."). Em **Detalhes técnicos** fica o comando exato e os passos
   que o sistema executa. Se alguma máquina não respondeu no WinRM na última verificação,
   aparece um aviso, sem bloquear.

**Iniciar implantação** leva direto ao Monitoramento, com a implantação aberta.

### Desinstalar

![Desinstalação](https://github.com/rebecalara/remote-software-deployer/raw/main/docs/img/08-desinstalacao-revisao.png)

- MSI é desinstalado pelo **ProductCode** (`msiexec /x`). Nada é copiado para a máquina.
- Se o programa não estiver instalado na máquina, nada é executado e ela conclui com o aviso
  "não estava instalado".

![Desinstalação pelo inventário](https://github.com/rebecalara/remote-software-deployer/raw/main/docs/img/10-desinstalacao-inventario.png)

- Em **Desinstalar**, o passo 2 lista o software encontrado no inventário das máquinas
  selecionadas, com em quantas delas ele está.
- Um produto fora do catálogo exige uma confirmação na revisão.
- Um programa que não é MSI só pode ser desinstalado pelo comando silencioso que o próprio
  fabricante declarou, e só se o servidor tiver essa opção ligada.

## Monitoramento

![Monitoramento](https://github.com/rebecalara/remote-software-deployer/raw/main/docs/img/06-monitoramento.png)

- **Em andamento** e **Encerradas nas últimas 24 h**. A tela se atualiza a cada 3 s enquanto
  houver algo em andamento.
- Clique numa implantação para abrir as máquinas, com a fase (conectando, copiando o
  instalador, conferindo o hash, instalando…), o status, o tempo e o código de saída.
  Clique numa máquina para ver o log.
- **Parcial:** algumas máquinas concluíram e outras falharam.
- **Cancelar pendentes** cancela as máquinas ainda na fila; as que já estão instalando
  terminam.
- "Todas / Minhas implantações" filtra pelas suas.

## Histórico

![Histórico](https://github.com/rebecalara/remote-software-deployer/raw/main/docs/img/07-historico.png)

- Implantações encerradas, com filtros por período, ação, status (inclusive Parcial),
  software e máquina. Os filtros ficam no endereço: dá para copiar o link.
- Abra uma implantação para ver as máquinas e o log de cada uma. No exemplo, a cópia do
  instalador falhou porque a porta 445 da estação não estava liberada.
- **Exportar CSV** baixa uma linha por máquina, com os mesmos filtros da tela (até 10.000
  linhas).

## Perfis

| Ação | Administrador | Operador | Leitor |
|---|---|---|---|
| Ver todas as telas e o histórico, exportar CSV | ✓ | ✓ | ✓ |
| Sincronizar com o AD e verificar o WinRM | ✓ | ✓ | — |
| Alterar o catálogo e enviar instaladores | ✓ | ✓ | — |
| Implantar, desinstalar e cancelar | ✓ | ✓ | — |
| Consultar o inventário ao vivo | ✓ | ✓ | só a última consulta |
