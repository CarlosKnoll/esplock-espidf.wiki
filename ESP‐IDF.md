Nesta página se encontram informações pertinentes à extensão ESP-IDF.

# Instalação
As instruções para a instalação correta da extensão são:

1. Instalar o [VSCode](https://code.visualstudio.com/Download).
2. Procurar e instalar a extensão.

<p align="center">
  <img src="https://github.com/CarlosKnoll/esplock-espidf/assets/37182600/3d080fa1-7e0e-4989-8bfb-f0aba7d2bb33" />
</p>

3. Configurar a extensão:

<p align="center">
  <img src="https://github.com/CarlosKnoll/esplock-espidf/assets/37182600/8dd827da-a144-4db1-b7c7-ade2633077a4" />
</p>

## Possíveis problemas
Durante a instalação, um problema encontrado foi referente as variáveis de ambiente do python e conflito entre versões.

***

# Utilizando a extensão
Para criar um novo projeto, o procedimento é:
1. Abrir o menu da extensão.
2. Escolher `New Project Wizard`, que irá abrir uma janela com diversos parâmetros a serem preenchidos.
  * `Project name`: Nome do projeto.
  * `Enter Project directory`: Buscar o diretório onde o projeto será armazenado.
  * `Choose ESP-IDF Target`: Escolher o módulo ESP utilizado para o desenvolvimento.
  * `Choose serial port`: Escolher a porta de comunicação com o ESP.
3. Clicar em `Choose template`.

<p align="center">
  <img src="https://github.com/CarlosKnoll/esplock-espidf/assets/37182600/e51c50e7-4396-46b9-92e0-23975473eec5" />
</p>

4. Na nova página, escolha um dos diversos modelos/exemplos disponíveis.
  * Ao selecionar o modelo/exemplo desejado, será expandido uma documentação com detalhes sobre sua escolha.
5. Clique em `Creat project using template [...]`

<p align="center">
  <img src="https://github.com/CarlosKnoll/esplock-espidf/assets/37182600/1ffd2d25-32c1-4f26-8ab6-829b1a26d05f" />
</p>

6. Construa o projeto.
7. Flash.
8. Monitore.

<p align="center">
  <img src="https://github.com/CarlosKnoll/esplock-espidf/assets/37182600/c262068d-db64-420c-8f5b-39b02bd631c8" />
</p>

***

## SDK Configuration Editor
Caso seja necessário alterar configurações do projeto após sua criação, é muito provável que essa alteração possa ser feita através do SDK Configuration Editor.
O SDK Configuration Editor, ou MenuConfig, é a ferramenta dentro da extensão ESP-IDF que permite a configuração de diversos parâmetros do ESP. Existe duas maneiras de utilizar o MenuConfig:
1. Interface com o usuário: Dentro do projeto, abrir a extensão e acessar a interface através do menu da extensão, ou ainda pelo atalho na barra inferior.

<p align="center">
  <img src="https://github.com/CarlosKnoll/esplock-espidf/assets/37182600/a9be4e32-84ae-4207-b83c-a03366865c6b" />
</p>

  * **IMPORTANTE:** Ao realizar modificações pela interface, lembrar sempre de salvar as alterações.

2. Linha de comando: No terminal do VSCode, executar o comando “idf.py menuconfig”

<p align="center">
  <img src="https://github.com/CarlosKnoll/esplock-espidf/assets/37182600/88dff83a-8e57-4fd7-87c0-d7b809e38625" />
</p>

Além das teclas de navegação mostradas pelo menu, caso não seja possível navegar pelas teclas direcionais, as teclas “J” e “K” funcionam para navegação.

<p align="center">
  <img src="https://github.com/CarlosKnoll/esplock-espidf/assets/37182600/fc2e62ed-7515-4dda-a0cd-8aa8882ab145" />
</p>

***

## Monitoramento
Para poder monitorar o ESP durante a execução do programa, deve-se configurar corretamente a frequência do cristal de oscilação, caso contrário, pode acontecer de o monitoramento ser inelegível.

<p align="center">
  <img src="https://github.com/CarlosKnoll/esplock-espidf/assets/37182600/7b6bc4f1-803b-4757-9cbf-d1c696129a28" />
</p>

Esta configuração pode ser encontrada no menuconfig em: `Component config → Hardware Settings → Main XTAL Config → Main XTAL frequency`. O kit utilizado durante o desenvolvimento tem um cristal de frequência 26MHz.

<p align="center">
  <img src="https://github.com/CarlosKnoll/esplock-espidf/assets/37182600/6eb4a3bf-c9d8-4c18-b4c0-7cf2c5bce5fa" />
</p>

***

## Instalação de componentes adicionais
O plug-in ESP-IDF para o VSCode contém diversas componentes por padrão. No entanto, existem também componentes legadas e/ou desenvolvidas pela comunidade. Para realizar a instalação destas componentes extras, basta:
1. Fazer o download da componente desejada e extrair o conteúdo em um diretório próprio.

<p align="center">
  <img src="https://github.com/CarlosKnoll/esplock-espidf/assets/37182600/0c3ffdd0-e2db-4814-a026-fa354ca62ee3" />
</p>

2. Recortar este diretório contendo os arquivos da componente e colar no diretório `components` da sua instalação do ESP-IDF: `IDF_PATH\components\`

<p align="center">
  <img src="https://github.com/CarlosKnoll/esplock-espidf/assets/37182600/d9732f5d-57ec-4555-936d-41f66d7463f1" />
</p>
