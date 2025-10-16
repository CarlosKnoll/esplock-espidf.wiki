Esta wiki tem como propósito a documentação do projeto e a experiência com o framework da espressif, relatando problemas e soluções encontradas durante o desenvolvimento, bem como detalhes relevantes.

***

# Sobre o kit de desenvolvimento
Na página a seguir se encontram detalhes sobre o kit utilizado durante o desenvolvimento do projeto.
* [Heltec WiFi LoRa 32 (V2)](https://github.com/CarlosKnoll/esplock-espidf/wiki/Características-‐-Kit-Heltec-WiFi-LoRa-32-(V2))

***

# Sobre a plataforma de desenvolvimento
Para o desenvolvimento deste projeto, foi utilizado o framework ESP-IDF da Espressif, através da extensão ESP-IDF do software Visual Studio Code.
* [ESP-IDF](https://github.com/CarlosKnoll/esplock-espidf/wiki/ESP‐IDF)
  * [Instalação](https://github.com/CarlosKnoll/esplock-espidf/wiki/ESP‐IDF#instalação)
  * [SDK Configuration Editor (menuconfig)](https://github.com/CarlosKnoll/esplock-espidf/wiki/ESP‐IDF#sdk-configuration-editor)
  * [Monitoramento](https://github.com/CarlosKnoll/esplock-espidf/wiki/ESP‐IDF#monitoramento)
  * [Instalação de componentes adicionais](https://github.com/CarlosKnoll/esplock-espidf/wiki/ESP‐IDF#instalação-de-componentes-adicionais)

***

# Principais funcionalidades do projeto
Este projeto conta com algumas funcionalidades essenciais para seu funcionamento. A seguir se encontram as páginas que detalham a implementação destas funcionalidades.

<div align="center">

| Funcionalidade  | Referência na wiki |
| ------------- | ------------- |
| Operação como Access Point  | [ESP como Access Point](https://github.com/CarlosKnoll/esplock-espidf/wiki/ESP-como-Access-Point)  |
| Webserver embarcado  | [Webserver](https://github.com/CarlosKnoll/esplock-espidf/wiki/Webserver)  |
| Comunicação por protocolo websockets | [Websockets](https://github.com/CarlosKnoll/esplock-espidf/wiki/Websockets) |
| Módulo RFID | [Interface com RC522a](https://github.com/CarlosKnoll/esplock-espidf/wiki/Interface-com-Módulo-RFID) |
| Banco de dados interno | [SQlite3](https://github.com/CarlosKnoll/esplock-espidf/wiki/Componente-SQLite3) |

</div>

***

# Componentes do projeto
Além de alguns componentes já instalados nativamente com a extensão ESP-IDF, também foi necessário utilizar algumas componentes externas:
* [esp-idf-rc522](https://github.com/abobija/esp-idf-rc522)
* [esp32-idf-sqlite3](https://github.com/siara-cc/esp32-idf-sqlite3)

***

# [Referências](https://github.com/CarlosKnoll/esplock-espidf/wiki/Referências)