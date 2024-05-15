É utilizado o protocolo websockets para a comunicação entre o webserver embarcado no ESP e o cliente.

***

# Mensagens

***

## Cliente → Server

***

### Página Inicial

<p align="center">
  <img src="https://github.com/CarlosKnoll/esplock-espidf/assets/37182600/e32ff568-ef11-46ef-87f6-8f0e50e505dc" />
</p>

* Atualização de data:

Automaticamente ao abrir a página inicial do sistema, o cliente envia uma mensagem visando atualizar o relógio interno do ESP para a data atual. Esta mensagem utiliza o objeto `Date` da linguagem javascript para a construção da mensagem.

A construção da mensagem e envio para o servidor acontece no arquivo `esplockMain.js`.

Esta mensagem tem o formato: `epoch=ss,mm,hh,DD,MM,YYYY`. 

Nota-se que, por padrão, o índice de meses do objeto Date inicia em zero. No exemplo abaixo, o mês é maio, apesar da mensagem informar 4.

<p align="center">
  <img src="https://github.com/CarlosKnoll/esplock-espidf/assets/37182600/a93d85be-4b72-4dc1-bbcb-147705cdb9ba" />
</p>

***

### Página de acessos

<p align="center">
  <img src="https://github.com/CarlosKnoll/esplock-espidf/assets/37182600/bacae41b-4b2e-469b-8807-5e954d273b34" />
</p>

* População da tabela de histórico de acessos:

Automaticamente ao abrir a página de acessos, o cliente envia uma mensagem visando popular a tabela de histórico de acessos. Esta é uma mensagem padronizada, alterando dinamicamente apenas o número da página em que o cliente se encontra. Esta informação é utilizada no servidor para estabelecer limites para a query que busca os dados do histórico do banco de dados.

Além de enviada ao abrir a página, esta mensagem se repete ao ser detectado um novo acesso, atualizando o banco de dados e, portanto, atualizando o histórico, e também quando o cliente tem interações com os botões de troca de página.

A construção da mensagem e envio para o servidor acontece no arquivo `esplockAccess.js`.

Esta mensagem tem o formato: `populateAccess;numPage=n`. 

<p align="center">
  <img src="https://github.com/CarlosKnoll/esplock-espidf/assets/37182600/c3a62daa-c2fe-4b43-8bd1-25073744c78b" />
</p>

* Download do histórico de acessos

Ao interagir com o botão de `Download`, o cliente envia uma mensagem para o servidor, buscando gerar um arquivo CSV com o histórico de acessos completo, presente no banco de dados. Esta é uma mensagem padronizada.

A construção da mensagem e envio para o servidor acontece no arquivo `esplockAccess.js`.

Esta mensagem tem o formato: `get`. 

<p align="center">
  <img src="https://github.com/CarlosKnoll/esplock-espidf/assets/37182600/a01a1983-c4ea-4844-830b-e38891904ca2" />
</p>

Nota-se que a implementação atual não faz a limpeza dos arquivos, ou seja, o banco de dados continua com os dados do histórico, **e também permanece o arquivo CSV gerado no filesystem SPIFFS do ESP**, que tem um tamanho considerável e pode acarretar em problemas de armazenamento.

* Limpar o histórico de acessos

Ao interagir com o botão de `Limpar`, o cliente envia uma mensagem para o servidor, buscando limpar o histórico de acessos presente no banco de dados. Esta é uma mensagem padronizada.

Além disso, com a implementação atual, **esta mensagem também é responsável pela limpeza do arquivo CSV** gerado pelo botão de download.

A construção da mensagem e envio para o servidor acontece no arquivo `esplockAccess.js`.

Esta mensagem tem o formato: `clear`. 

<p align="center">
  <img src="https://github.com/CarlosKnoll/esplock-espidf/assets/37182600/ffb730de-e19b-4f58-a55b-d43673363928" />
</p>

***

### Página de usuários

<p align="center">
  <img src="https://github.com/CarlosKnoll/esplock-espidf/assets/37182600/786de8f0-0993-4fd7-ab36-e891bb3ddf94" />
</p>

* População da tabela de usuários:

Automaticamente ao abrir a página de usuários, o cliente envia uma mensagem visando popular a tabela de lista de usuários. Esta é uma mensagem padronizada, alterando dinamicamente apenas o número da página em que o cliente se encontra. Esta informação é utilizada no servidor para estabelecer limites para a query que busca a lista de usuários do banco de dados.

Além de enviada ao abrir a página, esta mensagem se repete ao ser detectado um novo cadastro e ao remover um cadastro, atualizando o banco de dados e, portanto, atualizando a lista, e também quando o cliente tem interações com os botões de troca de página.

A construção da mensagem e envio para o servidor acontece no arquivo `esplockUsers.js`.

Esta mensagem tem o formato: `populateUsers;numPage=n`. 

<p align="center">
  <img src="https://github.com/CarlosKnoll/esplock-espidf/assets/37182600/308acdb7-79ad-41bf-8528-d03c8c75814e" />
</p>

* Remoção de usuários:

Ao receber os dados para popular a lista de usuários, uma das informações devolvidas pelo servidor é o ID do cadastro do usuário, que é utilizado para atribuir diferentes IDs para os botões de remoção de usuário, visando diferenciá-los.

Com isto em mente, a forma com que a remoção de usuários é comunicada ao servidor é enviando esta informação do ID do cadastro.

A construção da mensagem e envio para o servidor acontece no arquivo `esplockUsers.js`.

Esta mensagem tem o formato: `removeUser=ID;numPage=n`. 

<p align="center">
  <img src="https://github.com/CarlosKnoll/esplock-espidf/assets/37182600/98a1f8b2-45f2-432b-a3b6-f624f24fc5bd" />
</p>

***

### Página de novo usuário.

<p align="center">
  <img src="https://github.com/CarlosKnoll/esplock-espidf/assets/37182600/6da30a74-b3a2-4e4b-b5e1-a57336a7645a" />
</p>

<p align="center">
  <img src="https://github.com/CarlosKnoll/esplock-espidf/assets/37182600/71dc6f2c-fca5-4c21-ae0e-bbb28331b1fe" />
</p>


* Leitura da TAG RFID:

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


* Cancelamento Leitura da TAG RFID:

Durante o processo de requisição da TAG RFID, o cliente pode cancelar esta requisição a qualquer momento clicando no botão `Aguardando TAG...`, que prontamente informa o servidor que a TAG RFID não é mais necessária.

A construção da mensagem e envio para o servidor acontece no arquivo `esplockAddUser.js`.

Esta mensagem tem o formato: `cancelRFID`. 

<p align="center">
  <img src="https://github.com/CarlosKnoll/esplock-espidf/assets/37182600/8becfc22-70f8-4a94-889d-b6b1623a688a" />
</p>

***

### Página de novo acesso.

<p align="center">
  <img src="https://github.com/CarlosKnoll/esplock-espidf/assets/37182600/858db7dc-4862-4be7-a703-7e691aacf16b" />
</p>

<p align="center">
  <img src="https://github.com/CarlosKnoll/esplock-espidf/assets/37182600/1102fe1f-07ae-458b-a5f4-c62f01ef64ea" />
</p>

* Leitura da TAG RFID:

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

* Cancelamento Leitura da TAG RFID:

Durante o processo de requisição da TAG RFID, o cliente pode cancelar esta requisição a qualquer momento clicando no botão `Aguardando TAG...`, que prontamente informa o servidor que a TAG RFID não é mais necessária.

A construção da mensagem e envio para o servidor acontece no arquivo `esplockAddUser.js`.

Esta mensagem tem o formato: `cancelRFID`. 

<p align="center">
  <img src="https://github.com/CarlosKnoll/esplock-espidf/assets/37182600/17b7196f-4afa-459d-8aeb-1c352a660ffe" />
</p>

***

## Server → Cliente 