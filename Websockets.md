É utilizado o protocolo websockets para a comunicação entre o webserver embarcado no ESP e o cliente.

***

# Mensagens

<div align="center">

| Página | Direção | Referência na wiki |
| -------| ------- | ------------------ |
| Página inicial  | CLI → SVR | [Atualização de data](https://github.com/CarlosKnoll/esplock-espidf/wiki/Websockets#atualização-de-data-clisvr) |
| | |
| Página de acessos  | CLI → SVR | [População da tabela de histórico de acessos](https://github.com/CarlosKnoll/esplock-espidf/wiki/Websockets#população-da-tabela-de-histórico-de-acessos-clisvr) |
| Página de acessos  | CLI → SVR | [Download do histórico de acessos](https://github.com/CarlosKnoll/esplock-espidf/wiki/Websockets#download-do-histórico-de-acessos-clisvr) |
| Página de acessos  | CLI → SVR | [Limpar o histórico de acessos](https://github.com/CarlosKnoll/esplock-espidf/wiki/Websockets#limpar-o-histórico-de-acessos-clisvr) |
| Página de acessos  | CLI ← SVR | [População da tabela de histórico de acessos](https://github.com/CarlosKnoll/esplock-espidf/wiki/Websockets#população-da-tabela-de-histórico-de-acessos-clisvr-1) |
| | |
| Página de usuários | CLI → SVR | [População da tabela de usuários](https://github.com/CarlosKnoll/esplock-espidf/wiki/Websockets#população-da-tabela-de-usuários-clisvr) |
| Página de usuários | CLI → SVR | [Remoção de usuários](https://github.com/CarlosKnoll/esplock-espidf/wiki/Websockets#remoção-de-usuários-clisvr) |
| Página de usuários | CLI ← SVR | [População da tabela de usuários](https://github.com/CarlosKnoll/esplock-espidf/wiki/Websockets#população-da-tabela-de-usuários-clisvr-1) |
| Página de usuários | CLI ← SVR | [Remoção de usuários](https://github.com/CarlosKnoll/esplock-espidf/wiki/Websockets#remoção-de-usuários-clisvr-1) |
| | |
| Página de novo usuário | CLI → SVR | [Leitura da TAG RFID](https://github.com/CarlosKnoll/esplock-espidf/wiki/Websockets#leitura-da-tag-rfid-clisvr) |
| Página de novo usuário | CLI → SVR | [Cancelamento Leitura da TAG RFID](https://github.com/CarlosKnoll/esplock-espidf/wiki/Websockets#cancelamento-leitura-da-tag-rfid-clisvr) |
| Página de novo usuário | CLI → SVR | [Adicionar novo usuário](https://github.com/CarlosKnoll/esplock-espidf/wiki/Websockets#adicionar-novo-usuário-clisvr) |
| Página de novo usuário | CLI ← SVR | [Leitura da TAG RFID](https://github.com/CarlosKnoll/esplock-espidf/wiki/Websockets#leitura-da-tag-rfid-clisvr-1) |
| Página de novo usuário | CLI ← SVR | [Adicionar novo usuário](https://github.com/CarlosKnoll/esplock-espidf/wiki/Websockets#adicionar-novo-usuário-svrcli) |
| | |
| Página de novo acesso | CLI → SVR | [Leitura da TAG RFID](https://github.com/CarlosKnoll/esplock-espidf/wiki/Websockets#leitura-da-tag-rfid-clisvr-2) |
| Página de novo acesso | CLI → SVR | [Cancelamento Leitura da TAG RFID](https://github.com/CarlosKnoll/esplock-espidf/wiki/Websockets#cancelamento-leitura-da-tag-rfid-clisvr-1) |
| Página de novo acesso | CLI ← SVR | [Leitura da TAG RFID](https://github.com/CarlosKnoll/esplock-espidf/wiki/Websockets#leitura-da-tag-rfid-clisvr-3) |

</div>

***

## Página Inicial

<p align="center">
  <img src="https://github.com/CarlosKnoll/esplock-espidf/assets/37182600/e32ff568-ef11-46ef-87f6-8f0e50e505dc" />
</p>

### Atualização de data (CLI→SVR):

Automaticamente ao abrir a página inicial do sistema, o cliente envia uma mensagem visando atualizar o relógio interno do ESP para a data atual. Esta mensagem utiliza o objeto `Date` da linguagem javascript para a construção da mensagem.

A construção da mensagem e envio para o servidor acontece no arquivo `esplockMain.js`.

Esta mensagem tem o formato: `epoch=ss,mm,hh,DD,MM,YYYY`. 

Nota-se que, por padrão, o índice de meses do objeto Date inicia em zero. No exemplo abaixo, o mês é maio, apesar da mensagem informar 4.

<p align="center">
  <img src="https://github.com/CarlosKnoll/esplock-espidf/assets/37182600/a93d85be-4b72-4dc1-bbcb-147705cdb9ba" />
</p>

***

## Página de acessos

<p align="center">
  <img src="https://github.com/CarlosKnoll/esplock-espidf/assets/37182600/bacae41b-4b2e-469b-8807-5e954d273b34" />
</p>

### População da tabela de histórico de acessos (CLI→SVR):

Automaticamente ao abrir a página de acessos, o cliente envia uma mensagem visando popular a tabela de histórico de acessos. Esta é uma mensagem padronizada, alterando dinamicamente apenas o número da página em que o cliente se encontra. Esta informação é utilizada no servidor para estabelecer limites para a query que busca os dados do histórico do banco de dados.

Além de enviada ao abrir a página, esta mensagem se repete ao ser detectado um novo acesso, atualizando o banco de dados e, portanto, atualizando o histórico, e também quando o cliente tem interações com os botões de troca de página.

A construção da mensagem e envio para o servidor acontece no arquivo `esplockAccess.js`.

Esta mensagem tem o formato: `populateAccess;numPage=n`. 

<p align="center">
  <img src="https://github.com/CarlosKnoll/esplock-espidf/assets/37182600/c3a62daa-c2fe-4b43-8bd1-25073744c78b" />
</p>

### População da tabela de histórico de acessos (CLI←SVR):

Ao receber o pedido para popular a tabela de acessos, o servidor utiliza o número da página como parâmetro da query realizada no banco de dados para obtenção dos dados e constrói a mensagem de retorno utilizando estes dados.

Na implementação atual, a mensagem de retorno é uma string exemplo, pois o banco de dados não está implementado.

~~A construção da mensagem e envio para o servidor acontece no arquivo `EM CONSTRUÇÃO`.~~ 

Esta mensagem tem o formato: `access#oldestID=n;data=[DADOS]`, onde os dados são obtidos do banco de dados.

O formato dos dados consiste em: `...;ID,NOME,TAG,DATA,AÇÃO;ID,NOME,TAG,DATA,AÇÃO;...`

A mensagem temporária atual, portanto: `access#oldestID=1;data=11,Cartão,C489122B,05/05/24 09:52:05,Entrada;10,Carlos,BD5777F0,05/05/24 09:51:39,Saída;9,Carlos,BD5777F0,26/03/24 18:17:00,Entrada`

<p align="center">
  <img src="https://github.com/CarlosKnoll/esplock-espidf/assets/37182600/e357adc0-c330-416d-bea6-8d8056349c07" />
</p>

Esta mensagem é interpretada pelo javascript `esplockAccess.js`, no cliente, que é encarregado de distinguir os dados e fazer a população da tabela de histórico de acessos.


### Download do histórico de acessos (CLI→SVR)

Ao interagir com o botão de `Download`, o cliente envia uma mensagem para o servidor, buscando gerar um arquivo CSV com o histórico de acessos completo, presente no banco de dados. Esta é uma mensagem padronizada.

A construção da mensagem e envio para o servidor acontece no arquivo `esplockAccess.js`.

Esta mensagem tem o formato: `get`. 

<p align="center">
  <img src="https://github.com/CarlosKnoll/esplock-espidf/assets/37182600/a01a1983-c4ea-4844-830b-e38891904ca2" />
</p>

Nota-se que a implementação atual não faz a limpeza dos arquivos, ou seja, o banco de dados continua com os dados do histórico, **e também permanece o arquivo CSV gerado no filesystem SPIFFS do ESP**, que tem um tamanho considerável e pode acarretar em problemas de armazenamento.

### Limpar o histórico de acessos (CLI→SVR)

Ao interagir com o botão de `Limpar`, o cliente envia uma mensagem para o servidor, buscando limpar o histórico de acessos presente no banco de dados. Esta é uma mensagem padronizada.

Além disso, com a implementação atual, **esta mensagem também é responsável pela limpeza do arquivo CSV** gerado pelo botão de download.

A construção da mensagem e envio para o servidor acontece no arquivo `esplockAccess.js`.

Esta mensagem tem o formato: `clear`. 

<p align="center">
  <img src="https://github.com/CarlosKnoll/esplock-espidf/assets/37182600/ffb730de-e19b-4f58-a55b-d43673363928" />
</p>

***

## Página de usuários

<p align="center">
  <img src="https://github.com/CarlosKnoll/esplock-espidf/assets/37182600/786de8f0-0993-4fd7-ab36-e891bb3ddf94" />
</p>

### População da tabela de usuários (CLI→SVR):

Automaticamente ao abrir a página de usuários, o cliente envia uma mensagem visando popular a tabela de lista de usuários. Esta é uma mensagem padronizada, alterando dinamicamente apenas o número da página em que o cliente se encontra. Esta informação é utilizada no servidor para estabelecer limites para a query que busca a lista de usuários do banco de dados.

Além de enviada ao abrir a página, esta mensagem se repete ao ser detectado um novo cadastro e ao remover um cadastro, atualizando o banco de dados e, portanto, atualizando a lista, e também quando o cliente tem interações com os botões de troca de página.

A construção da mensagem e envio para o servidor acontece no arquivo `esplockUsers.js`.

Esta mensagem tem o formato: `populateUsers;numPage=n`. 

<p align="center">
  <img src="https://github.com/CarlosKnoll/esplock-espidf/assets/37182600/308acdb7-79ad-41bf-8528-d03c8c75814e" />
</p>

### População da tabela de usuários (CLI←SVR):

Ao receber o pedido para popular a tabela de usuários, o servidor utiliza o número da página como parâmetro da query realizada no banco de dados para obtenção dos dados e constrói a mensagem de retorno utilizando estes dados.

Na implementação atual, a mensagem de retorno é uma string exemplo, pois o banco de dados não está implementado.

~~A construção da mensagem e envio para o servidor acontece no arquivo `EM CONSTRUÇÃO`.~~ 

Esta mensagem tem o formato: `users#oldestID=n;data=[DADOS]`, onde os dados são obtidos do banco de dados.

O formato dos dados consiste em: `...;ID,NOME,TAG;ID,NOME,TAG;...`

A mensagem temporária atual, portanto: `users#oldestID=1;data=12,Carlos,BD5777F0;11,Cartão,C489122B`

<p align="center">
  <img src="https://github.com/CarlosKnoll/esplock-espidf/assets/37182600/72e92e2b-c650-452a-8169-274a066c73c1" />
</p>

Esta mensagem é interpretada pelo javascript `esplockUsers.js`, no cliente, que é encarregado de distinguir os dados e fazer a população da tabela de lista de usuários.

### Remoção de usuários (CLI→SVR):

Ao receber os dados para popular a lista de usuários, uma das informações devolvidas pelo servidor é o ID do cadastro do usuário, que é utilizado para atribuir diferentes IDs para os botões de remoção de usuário, visando diferenciá-los.

Portanto, a forma com que a remoção de usuários é comunicada ao servidor é enviando esta informação do ID do cadastro.

A construção da mensagem e envio para o servidor acontece no arquivo `esplockUsers.js`.

Esta mensagem tem o formato: `removeUser=ID;numPage=n`. 

<p align="center">
  <img src="https://github.com/CarlosKnoll/esplock-espidf/assets/37182600/98a1f8b2-45f2-432b-a3b6-f624f24fc5bd" />
</p>

### Remoção de usuários (CLI←SVR):

Após a conclusão da remoção do usuário, o servidor envia uma mensagem informando que uma modificação da lista de usuários cadastrados foi detectada.

A construção da mensagem e envio para o servidor acontece no arquivo `Websockets.c`.

Esta mensagem tem o formato: `updateUsers#add`.

<p align="center">
  <img src="https://github.com/CarlosKnoll/esplock-espidf/assets/37182600/340c7b07-099b-4264-9712-d4ca024f11cc" />
</p>

Esta mensagem é interpretada pelo javascript `esplockUsers.js`, no cliente, que é encarregado de identificar a mensagem, alertar os clientes sobre a alteração, e logo em seguida fazer uma nova requisição ao servidor para popular a tabela novamente, agora com a lista de usuários modificada.

***

## Página de novo usuário.

<p align="center">
  <img src="https://github.com/CarlosKnoll/esplock-espidf/assets/37182600/6da30a74-b3a2-4e4b-b5e1-a57336a7645a" />
</p>

<p align="center">
  <img src="https://github.com/CarlosKnoll/esplock-espidf/assets/37182600/71dc6f2c-fca5-4c21-ae0e-bbb28331b1fe" />
</p>


### Leitura da TAG RFID (CLI→SVR):

A requisição para a leitura da TAG RFID durante o cadastro de um novo usuário ocorre em duas etapas:
1. Ao clicar no botão `Ler TAG RFID`, o cliente envia uma mensagem padronizada inicial, informando o servidor que, neste momento, é desejado, obrigatoriamente, um retorno contendo uma TAG RFID válida.
2. Caso o retorno do servidor não seja uma TAG RFID válida, o processo se repete, até que o retorno seja válido ou o usuário cancele o processo. 

Este loop de mensagens entre o servidor e o cliente foi implementado para que a leitura não seja retentiva, de forma que permita o usuário cancelar esta requisição a qualquer momento.

A construção destas mensagens e envio para o servidor acontece no arquivo `esplockAddUser.js`.

A mensagem inicial tem o formato: `loopRFID`. 

A mensagem de persistência tem o formato: `readRFID`. 

<p align="center">
  <img src="https://github.com/CarlosKnoll/esplock-espidf/assets/37182600/d6809901-8de9-42a3-9cc6-24cd1ebc69d6" />
</p>

### Leitura da TAG RFID (CLI←SVR):

Após identificar a primeira mensagem `loopRFID`, o servidor inicializa uma variável para a TAG lida com o valor 0, não aceita pelo javascript do cliente, e persistentemente retorna uma mensagem para o cliente informando a última TAG lida. Eventualmente, quando a leitura de uma TAG nova acontece, esta variável não será mais 0, o que é identificado pelo javascript `esplockAddUser.js` ,do cliente, encerrando o processo e populando o campo ID do formulário de cadastro do novo usuário.

A construção destas mensagens e envio para o cliente acontece no arquivo `Websocket.c`, enquanto a leitura e obtenção da TAG acontece no arquivo `RFID.c`

A mensagem tem o formato: `newUserId=ID`. 

<p align="center">
  <img src="https://github.com/CarlosKnoll/esplock-espidf/assets/37182600/064429ef-49eb-44d8-ae82-4ad2891531ea" />
</p>

### Cancelamento Leitura da TAG RFID (CLI→SVR):

Durante o processo de requisição da TAG RFID, o cliente pode cancelar esta requisição a qualquer momento clicando no botão `Aguardando TAG...`, que prontamente informa o servidor que a TAG RFID não é mais necessária.

A construção da mensagem e envio para o servidor acontece no arquivo `esplockAddUser.js`.

Esta mensagem tem o formato: `cancelRFID`. 

<p align="center">
  <img src="https://github.com/CarlosKnoll/esplock-espidf/assets/37182600/8becfc22-70f8-4a94-889d-b6b1623a688a" />
</p>

### Adicionar novo usuário (CLI→SVR):

Ao clicar no botão `Adicionar`, o cliente envia os dados do formulário para o servidor.

A construção da mensagem e envio acontecem no arquivo `esplockAddUser.js`.

Esta mensagem tem o formato: `addUser:User=[USUARIO];ID=[ID]`.

<p align="center">
  <img src="https://github.com/CarlosKnoll/esplock-espidf/assets/37182600/21d63a2a-64f7-4bcc-915b-ff8411621855" />
</p>

### Adicionar novo usuário (SVR→CLI):

Após identificar a mensagem requerendo uma adição de usuário, o servidor faz uma verificação para garantir que a TAG fornecida não se encontra cadastrada no sistema. Desta verificação, podemos ter dois resultados:
1. O sistema identifica que a TAG já está presente no banco de dados.

Neste caso, a mensagem retornada para o cliente tem o formato: `unavailable`. ~~(Atualmente não implementado).~~

2. O sistema não identifica a TAG como já cadastrada.

Logo após o cadastro do novo usuário, a mensagem retornada para o cliente tem o formato `success#add`.

A construção da mensagem de resposta acontece no arquivo `Websockets.c`.

<p align="center">
  <img src="https://github.com/CarlosKnoll/esplock-espidf/assets/37182600/b7c47c6f-0804-46f4-bdb6-6bd7f8f664f5" />
</p>

***

## Página de novo acesso.

<p align="center">
  <img src="https://github.com/CarlosKnoll/esplock-espidf/assets/37182600/858db7dc-4862-4be7-a703-7e691aacf16b" />
</p>

<p align="center">
  <img src="https://github.com/CarlosKnoll/esplock-espidf/assets/37182600/1102fe1f-07ae-458b-a5f4-c62f01ef64ea" />
</p>

### Leitura da TAG RFID (CLI→SVR):

A requisição para a leitura da TAG RFID durante a operação manual de um novo acesso ocorre em duas etapas:
1. Ao clicar no botão `Ler TAG RFID`, o cliente envia uma mensagem padronizada inicial, informando o servidor que, neste momento, é desejado, obrigatoriamente, um retorno contendo uma TAG RFID válida.
2. Caso o retorno do servidor não seja uma TAG RFID válida, o processo se repete, até que o retorno seja válido ou o usuário cancele o processo. 

Este loop de mensagens entre o servidor e o cliente foi implementado para que a leitura não seja retentiva, de forma que permita o usuário cancelar esta requisição a qualquer momento.

A construção destas mensagens e envio para o servidor acontece no arquivo `esplockNewAccess.js`.

A mensagem inicial tem o formato: `loopRFID`. 

A mensagem de persistência tem o formato: `accessRFID`. 

<p align="center">
  <img src="https://github.com/CarlosKnoll/esplock-espidf/assets/37182600/c6c4431a-850f-4aa9-9f40-aa885ac8bb17" />
</p>

### Leitura da TAG RFID (CLI←SVR):

Após identificar a primeira mensagem `loopRFID`, o servidor inicializa uma variável para a TAG lida com o valor 0, não aceita pelo javascript do cliente, e persistentemente retorna uma mensagem para o cliente informando a última TAG lida. Eventualmente, quando a leitura de uma TAG nova acontece, esta variável não será mais 0, o que é identificado pelo javascript `esplockNewAccess.js` ,do cliente, encerrando o processo e populando o campo ID do formulário de cadastro do novo usuário.

A construção destas mensagens e envio para o cliente acontece no arquivo `Websocket.c`, enquanto a leitura e obtenção da TAG acontece no arquivo `RFID.c`

A mensagem tem o formato: `NewAccess=NOME;TAG`. 

<p align="center">
  <img src="https://github.com/CarlosKnoll/esplock-espidf/assets/37182600/dab3803f-b57c-44f1-82dc-0d9d6a8da367" />
</p>

### Cancelamento Leitura da TAG RFID (CLI→SVR):

Durante o processo de requisição da TAG RFID, o cliente pode cancelar esta requisição a qualquer momento clicando no botão `Aguardando TAG...`, que prontamente informa o servidor que a TAG RFID não é mais necessária.

A construção da mensagem e envio para o servidor acontece no arquivo `esplockAddUser.js`.

Esta mensagem tem o formato: `cancelRFID`. 

<p align="center">
  <img src="https://github.com/CarlosKnoll/esplock-espidf/assets/37182600/17b7196f-4afa-459d-8aeb-1c352a660ffe" />
</p>
