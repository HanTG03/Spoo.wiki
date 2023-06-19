# AWS와 Node-red 실습

## AWS란?


AWS는 Amazon Web Services (AWS)는 아마존닷컴에서 제공하는 클라우드 컴퓨팅 플랫폼입니다.

AWS는 기업과 개인에게 다양한 클라우드 기반 서비스를 제공하여 IT 인프라를 구축하고 운영할 수 있는 환경을 제공합니다. 

AWS는 인터넷을 통해 제공되며 필요한 서비스만 선택하여 사용할 수 있습니다.

AWS는 데이터베이스, 분석, 인공지능, 인터넷 물건(IoT), 보안, 개발 도구 등 다양한 서비스를 제공합니다. 

AWS는 탄력적이고 안정적인 인프라를 제공하여 사용자가 필요한 만큼 리소스를 확장하거나 축소할 수 있으며, 

사용한 만큼의 비용만 지불하면 되는 특징을 가지고 있습니다. 이를 통해 기업은 비용과 시간을 절약하면서

유연하고 확장 가능한 IT 인프라를 구축할 수 있습니다.



## Node-red란?


Node-RED는 시각적 프로그래밍 도구로서, 흐름 기반 프로그래밍을 지원하는 오픈 소스 툴킷입니다. 

이 툴킷은 웹 브라우저 기반의 사용자 인터페이스를 제공하며, 사용자들이 IoT (사물 인터넷) 애플리케이션, 

워크플로우 자동화, 데이터 통합 등 다양한 작업을 시각적으로 구성할 수 있도록 돕습니다.

Node-RED의 핵심 개념은 "노드"와 "흐름"입니다. 노드는 작업의 기본 단위로, 

입력을 받아 처리하거나 출력을 생성하는 독립적인 기능을 수행합니다. 예를 들어, HTTP 요청을 처리하는 노드, 

데이터베이스에 쿼리를 실행하는 노드, 센서에서 데이터를 수집하는 노드 등이 있습니다. 

사용자는 이러한 노드를 시각적으로 연결하여 흐름을 구성할 수 있습니다.



## AWS와 Node-red


AWS는 클라우드 컴퓨팅 플랫폼으로, 다양한 클라우드 서비스를 제공합니다. 이러한 서비스는 인프라 구축, 

데이터 저장, 데이터 분석, 인공지능, 웹 애플리케이션 호스팅 등 다양한 영역을 커버합니다. 

AWS는 기업과 개인에게 유연하고 확장 가능한 인프라를 제공하므로, 애플리케이션 및 서비스를 

구축하고 배포하기에 이상적인 환경을 제공합니다.

## 코드

```
#include "secrets.h" 

#include <WiFiClientSecure.h>

#include <MQTTClient.h>

#include <ArduinoJson.h>

#include "WiFi.h"

// The MQTT topics that this device should publish/subscribe

#define AWS_IOT_PUBLISH_TOPIC   "esp32/pub"

#define AWS_IOT_SUBSCRIBE_TOPIC "esp32/sub"

WiFiClientSecure net = WiFiClientSecure();

MQTTClient client = MQTTClient(256);

void connectAWS()
{
  // Wi-Fi 연결 설정
  WiFi.mode(WIFI_STA);
  WiFi.begin(WIFI_SSID, WIFI_PASSWORD);
  
  Serial.println("Wi-Fi에 연결 중");

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  // AWS IoT 디바이스 자격증명을 위한 WiFiClientSecure 설정
  net.setCACert(AWS_CERT_CA);
  net.setCertificate(AWS_CERT_CRT);
  net.setPrivateKey(AWS_CERT_PRIVATE);

  // AWS 엔드포인트에 MQTT 브로커 연결
  client.begin(AWS_IOT_ENDPOINT, 8883, net);

  // 메시지 핸들러 생성
  client.onMessage(messageHandler);

  Serial.print("AWS IoT에 연결 중");

  while (!client.connect(THINGNAME)) {
    Serial.print(".");
    delay(100);
  }

  if (!client.connected()) {
    Serial.println("AWS IoT 연결 실패!");
    return;
  }

  // 토픽 구독
  client.subscribe(AWS_IOT_SUBSCRIBE_TOPIC);

  Serial.println("AWS IoT 연결 완료!");
}

void publishMessage()
{
  // JSON 문서 생성
  StaticJsonDocument<200> doc;
  doc["time"] = millis();
  doc["sensor_a0"] = analogRead(0);

  char jsonBuffer[512];
  serializeJson(doc, jsonBuffer); // JSON 데이터를 문자열로 직렬화

  // MQTT를 통해 메시지 발행
  client.publish(AWS_IOT_PUBLISH_TOPIC, jsonBuffer);
}

void messageHandler(String &topic, String &payload) {
  Serial.println("수신: " + topic + " - " + payload);

  // JSON 데이터 처리 예시
  // StaticJsonDocument<200> doc;
  // deserializeJson(doc, payload);
  // const char* message = doc["message"];
}

void setup() {
  Serial.begin(9600);

  // AWS IoT에 연결
  connectAWS();
}

void loop() {
  // 메시지 발행
  publishMessage();

  // MQTT 클라이언트 루프 실행
  client.loop();

  delay(1000);
}

```

위 코드는 ESP32 기반 장치를 사용하여 AWS IoT와 통신하는 예시이다. 

이 예시 코드는 Arduino IDE를 사용하여 작성되었으며, 다음 라이브러리가 필요하다: WiFiClientSecure, MQTTClient, ArduinoJson, WiFi.

## 2차 실습 AWS MQTT와 Node-RED 출력

(해보려고 여러번 시도해보았으나 오류가 계속떠 방식만 불가피하게 진행하게되었습니다.)


```
#include "secrets.h"
#include <WiFiClientSecure.h>
#include <MQTTClient.h>
#include <ArduinoJson.h>
#include <DHT.h>
#include <WiFi.h>

#define AWS_IOT_PUBLISH_TOPIC   ""
#define AWS_IOT_SUBSCRIBE_TOPIC ""

#define DHT_PIN 13
#define DHT_TYPE DHT11

WiFiClientSecure net;
MQTTClient client;

DHT dht(DHT_PIN, DHT_TYPE);

void connectAWS()
{
  WiFi.mode(WIFI_STA);
  WiFi.begin(WIFI_SSID, WIFI_PASSWORD);

  while (WiFi.status() != WL_CONNECTED){
    delay(500);
  }

  net.setCACert(AWS_CERT_CA);
  net.setCertificate(AWS_CERT_CRT);
  net.setPrivateKey(AWS_CERT_PRIVATE);

  client.begin(AWS_IOT_ENDPOINT, 8883, net);

  client.onMessage(messageHandler);

  while (!client.connect(THINGNAME)) {
    delay(100);
  }

  if(!client.connected()){
    Serial.println("AWS IoT Timeout!");
    return;
  }

  client.subscribe(AWS_IOT_SUBSCRIBE_TOPIC);
}

void publishMessage(float temperature, float humidity)
{
  StaticJsonDocument<200> doc;
  doc["temperature"] = temperature;
  doc["humidity"] = humidity;
  char jsonBuffer[512];
  serializeJson(doc, jsonBuffer);

  client.publish(AWS_IOT_PUBLISH_TOPIC, jsonBuffer);
}

void messageHandler(String &topic, String &payload) {
  Serial.println("incoming: " + topic + " - " + payload);
}

void setup() {
  Serial.begin(9600);
  connectAWS();
  dht.begin();
}

void loop() {
  float temperature = dht.readTemperature();
  float humidity = dht.readHumidity();
  
  Serial.print("Temperature: ");
  Serial.print(temperature);
  Serial.print(" °C, Humidity: ");
  Serial.print(humidity);
  Serial.println(" %");

  StaticJsonDocument<200> doc;
  doc["temperature"] = temperature;
  doc["humidity"] = humidity;
  char jsonBuffer[512];
  serializeJson(doc, jsonBuffer);
  client.publish("node-red/esp32-data", jsonBuffer);

  publishMessage(temperature, humidity);

  client.loop();

  delay(1000);
}

```
### 코드설명

이 코드는 ESP32 기반 장치를 사용하여 DHT11 온습도 센서 데이터를 AWS IoT에 발행하는 예시입니다. 

이 코드는 Arduino IDE를 사용하여 작성되었으며, 다음 라이브러리가 필요합니다: WiFiClientSecure, MQTTClient, ArduinoJson, DHT, WiFi.

## Node-red 작성

![image](https://github.com/HanTG03/Spoo/assets/104801221/e60962df-cdad-451a-a9f0-b7938f6dc46a)

노드 배치

![image](https://github.com/HanTG03/Spoo/assets/104801221/259bef7d-f9c3-43a6-bed1-b20d0dfc92e1)


humidity function 설정

![image](https://github.com/HanTG03/Spoo/assets/104801221/4e9aecd4-88c7-4ff7-b37f-b432ccc38cfd)


temperature function 설정

## 실습 느낀점

이번 실습은 되게 복잡하게 느껴졌다. AWS와 Node-red 연결이 잘 안돼서 아쉬웠고, 

AWS를 알게되고, 다양한 활용 방법이 있을거라고 생각했고, 나중에 더 다양한 방법이 있을거 같아서 흥미로웠다.