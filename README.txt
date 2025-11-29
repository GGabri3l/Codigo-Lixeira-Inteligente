Como rodar o aplicativo
-----------------------

0- Conectar ESP32 e computador na mesma rede e substituir o IP no codigo do ESP

1- Baixar NodeJs

2- Achar o local da pasta: cd C:\Users\user\Desktop\Lixeira (no meu caso)

3- Inicie o servidor e deixar o terminal aberto: node server.js (caso precise apagar .js presentes (menos server.js)) comando: node server.js

4- abrir um segundo terminal, achando o local da pasta novamente ("2")

5- Execute o camando curl no segundo terminal: curl -X POST -H "Content-Type: application/json" -d "{}" http://localhost:3000/alert





#include <WiFi.h>
#include <HTTPClient.h>

// -----------------------------------------------------------------
// 1. CONFIGURAÇÕES DE REDE E SERVIDOR (ALTERE AQUI)
// -----------------------------------------------------------------
const char* ssid = "SEU_WIFI_SSID";
const char* password = "SUA_SENHA_WIFI";

// Endereço IP do computador rodando o servidor Node.js
// ATENÇÃO: Substitua por um IP real da sua rede local (ex: 192.168.1.100)
const char* serverHost = "192.168.1.100"; 
const int serverPort = 3000;
const char* serverEndpoint = "/alert";
// -----------------------------------------------------------------

#define TRIG_PIN 14
#define ECHO_PIN 27
#define LED_PIN 13

// Variável de controle para evitar múltiplos alertas
bool alertaEnviado = false;

// Função para conectar ao Wi-Fi
void connectToWiFi() {
  Serial.print("Conectando a ");
  Serial.println(ssid);
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }
  Serial.println("");
  Serial.println("WiFi conectado!");
  Serial.print("IP address: ");
  Serial.println(WiFi.localIP());
}

// Função para enviar o alerta HTTP POST para o servidor Node.js
void sendAlertToServer() {
  if (WiFi.status() == WL_CONNECTED) {
    HTTPClient http;
    
    String serverUrl = "http://" + String(serverHost ) + ":" + String(serverPort) + String(serverEndpoint);
    
    Serial.print("Enviando alerta para: ");
    Serial.println(serverUrl);

    http.begin(serverUrl );
    http.addHeader("Content-Type", "application/json" );

    // O corpo da requisição é vazio, conforme ajustamos no server.js
    int httpResponseCode = http.POST("{}" ); 

    if (httpResponseCode > 0 ) {
      Serial.print("HTTP Response code: ");
      Serial.println(httpResponseCode );
    } else {
      Serial.print("Erro ao enviar POST: ");
      Serial.println(httpResponseCode );
    }

    http.end( );
  } else {
    Serial.println("WiFi desconectado. Não foi possível enviar o alerta.");
  }
}

float medirDistancia() {
  digitalWrite(TRIG_PIN, LOW);
  delayMicroseconds(2);
  digitalWrite(TRIG_PIN, HIGH);
  delayMicroseconds(10);
  digitalWrite(TRIG_PIN, LOW);

  long duracao = pulseIn(ECHO_PIN, HIGH, 30000); // timeout 30 ms
  if (duracao == 0) return 999.0; // sem eco

  float distancia = duracao * 0.034 / 2.0; // calcula cm
  return distancia;
}

void setup() {
  pinMode(TRIG_PIN, OUTPUT);
  pinMode(ECHO_PIN, INPUT);
  pinMode(LED_PIN, OUTPUT);
  Serial.begin(115200);
  
  // Conecta ao Wi-Fi no início
  connectToWiFi();
}

void loop() {
  float dist = medirDistancia();

  Serial.print("Distancia: ");
  Serial.print(dist);
  Serial.println(" cm");

  float limiteCheio = 10.0;

  if (dist <= limiteCheio) {
    digitalWrite(LED_PIN, HIGH);
    
    // Se o limite foi atingido e o alerta ainda não foi enviado
    if (!alertaEnviado) {
      sendAlertToServer();
      alertaEnviado = true; // Marca como enviado para não enviar repetidamente
    }
    
  } else {
    digitalWrite(LED_PIN, LOW);
    
    // Se a lixeira não está mais cheia, reseta a flag do alerta
    if (alertaEnviado) {
      alertaEnviado = false;
    }
  }

  delay(500);
}

