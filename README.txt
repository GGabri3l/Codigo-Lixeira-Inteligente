PROJETO LIXEIRA INTELIGENTE (MQTT) - GUIA DE EXECUÇÃO

Guia para rodar o projeto de Lixeira Inteligente, que utiliza um ESP32 e um Broker MQTT público para comunicação em tempo real com uma interface web local.

-------------------------------------------------------------------
PARTE 1: CONFIGURAÇÃO DO ESP32
-------------------------------------------------------------------

### 1.1. Dependências Necessárias

Para compilar e rodar o código do ESP32, você precisa das seguintes bibliotecas no seu ambiente de desenvolvimento (ex: Arduino IDE):

*    Biblioteca: `PubSubClient`
    *   Como Instalar: No Arduino IDE, vá em `Sketch` > `Incluir Biblioteca` > `Gerenciar Bibliotecas...` e pesquise por `PubSubClient` (autor: Nick O'Leary).

### 1.2. Variáveis a Serem Alteradas no Código do ESP32

Abra o arquivo `esp32_mqtt_code_att.ino` e altere as seguintes linhas com suas informações de rede:

 `const char* ssid` | O nome da sua rede Wi-Fi (SSID). 
 `const char* password` | A senha da sua rede Wi-Fi. 

OBS: O código já está configurado para usar o Broker MQTT público `broker.hivemq.com` e o tópico `lixeira/alerta/principal`. Não altere essas configurações, a menos que deseje usar outro broker.

### 1.3. Execução do ESP32

1.  Conecte o ESP32 ao computador.
2.  Faça o upload do código `esp32_mqtt_code.ino` para a placa.
3.  Abra o Monitor Serial para acompanhar a conexão Wi-Fi e a publicação de alertas MQTT.



-------------------------------------------------------------------
PARTE 2: CONFIGURAÇÃO DO FRONTEND (NAVEGADOR)
-------------------------------------------------------------------

### 2.1. Dependências Necessárias

O frontend é composto por arquivos HTML, CSS e JavaScript. Para que o navegador possa se conectar ao Broker MQTT, o arquivo `index.html` deve ser servido por um servidor web local.

*   Software Necessário: Python
    *   O Python é usado para iniciar um servidor web simples, o que é necessário para que o navegador permita a conexão WebSocket com o Broker MQTT externo.

### 2.2. Comandos a Serem Executados no CMD (ou Terminal)

1.  Navegue até a pasta do Frontend:
    Abra o Prompt de Comando (CMD) ou PowerShell e use o comando `cd` para ir até a pasta que contém o `index.html` (a pasta `app/`):
       bash
    cd C:\caminho\para\sua\pasta\Lixeira\app
    

2.  Inicie o Servidor Web Local:
    Execute o seguinte comando para iniciar um servidor web simples na porta 8000:
    ```bash
    python -m http.server 8000
    ```
    *Se o comando `python` não funcionar, tente `python3 -m http.server 8000`.*

3.  Acesse a Aplicação:
    Abra seu navegador e acesse o endereço:
    ```
    http://localhost:8000
    ```



-------------------------------------------------------------------
PARTE 3: TESTE DE FUNCIONAMENTO
-------------------------------------------------------------------

1.  **Verifique a Conexão:** Abra o console do navegador (F12) e verifique se a mensagem `Conectado ao Broker MQTT!` aparece.
2.  **Acione o Alerta:** Coloque um objeto a 10 cm ou menos do sensor ultrassônico conectado ao ESP32.
3.  **Confirme a Ação:** A lixeira principal no seu navegador deve começar a vibrar e a imagem deve mudar para `lixeiraCheia.png`.
4.  **Parar o Alerta:** Clique na lixeira no navegador para reverter a imagem e parar a vibração.
