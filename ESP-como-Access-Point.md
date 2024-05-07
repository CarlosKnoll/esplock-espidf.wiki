# Exemplo ESP-IDF: SoftAP

1. Procurar dentro da extensão e criar o projeto utilizando o modelo SoftAP.

<p align="center">
  <img src="https://github.com/CarlosKnoll/esplock-espidf/assets/37182600/8741e168-9371-4554-ae3f-eb694dbbb6e4" />
</p>

  * _OPCIONAL_: Modificar as configurações do AP.

<p align="center">
  <img src="https://github.com/CarlosKnoll/esplock-espidf/assets/37182600/91c6f031-bfcf-4f53-aa6b-4ebba57f7058" />
</p>

2. Build, flash e monitor
<p align="center">
  <img src="https://github.com/CarlosKnoll/esplock-espidf/assets/37182600/567ff424-dfc0-4691-904c-8bbe66327da6" />
</p>

***

## Possíveis problemas:

1. Com as configurações padrão do exemplo, alguns dispositivos podem não ser capazes de encontrar/se conectar à rede.

<p align="center">
  <img src="https://github.com/CarlosKnoll/esplock-espidf/assets/37182600/f8b57bd9-acff-46c6-a909-5fb35a1a2eb3" />
</p>

<p align="center">
  <img src="https://github.com/CarlosKnoll/esplock-espidf/assets/37182600/04705072-f39e-4090-983e-690bb294fe72" />
</p>

  * Possível causa: O exemplo configura, por padrão, o AP com o certificado de segurança WPA3, que não é aceito por alguns dispositivos. Além disso, é também configurado que o AP não se associe com dispositivos não compatíveis com PMF (Protected Management Frames): Um padrão de segurança de conexões WiFI.

  * Solução: Desabilitar as configurações desejadas.

<p align="center">
  <img src="https://github.com/CarlosKnoll/esplock-espidf/assets/37182600/37845e05-798a-443d-b926-70221deba6ec" />
</p>

<p align="center">
  <img src="https://github.com/CarlosKnoll/esplock-espidf/assets/37182600/85c6ae70-1033-4ec5-b1e7-057cf222df4b" />
</p>




