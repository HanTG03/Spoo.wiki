## MQTT 란?

MQTT는 머신 대 머신 통신에 사용되는 표준 기반 메시징 프로토콜 또는 규칙 세트입니다. 스마트 센서, 웨어러블 및 기타 사물 인터넷(IoT) 디바이스는 일반적으로 리소스 제약이 있는 네트워크를 통해 제한된 대역폭으로 데이터를 전송하고 수신해야 합니다. 이러한 IoT 디바이스는 MQTT를 데이터 전송에 사용하는데, 구현이 쉽고 IoT 데이터를 효율적으로 전달할 수 있기 때문입니다. MQTT는 디바이스에서 클라우드로, 클라우드에서 디바이스로의 메시징을 지원합니다.

***

## 실습 방법

첫번째로 https://www.hivemq.com/demos/websocket-client/ 접속한다.

![image](https://github.com/HanTG03/Spoo/assets/104801221/11b642c6-d153-4801-a3d8-269c91725351)

EspMQTTClient라이브러리를 설치한다.

![image](https://github.com/HanTG03/Spoo/assets/104801221/1dd41f44-471f-482e-ab1a-b17fb28ffc69)

코드를 작성한다.

```
#include <EspMQTTClient.h>
#include <DHT.h>
#define DHTTYPE DHT11
DHT dht(13, DHTTYPE);
float temp1,humid1;
char temp[10];
char humid[10];
EspMQTTClient client(
"wifi", // SSID
"wifi-pw", // PW
"broker.mqtt-dashboard.com", // MQTT Broker 서버 IP
"MQTT_TestClient", // 클라이언트 이름
1883// MQTT 포트번호
);
void setup()
{
Serial.begin(115200);dht.begin();
client.enableDebuggingMessages();
client.enableLastWillMessage("TestClient/lastwill", "I am going offline");
}
void onConnectionEstablished(){
}
void loop() {
client.loop();
temp1 = dht.readTemperature();
humid1 = dht.readHumidity();
sprintf(temp, "%.2f" ,dht.readTemperature());
sprintf(humid, "%.2f" ,dht.readHumidity());
Serial.print(F("Humidity : "));
Serial.println(humid1);
Serial.print(F("Temperature : "));
Serial.println(temp1);
client.publish("temp", temp);
client.publish("humid", humid);
delay(5000);
}

```

MQTT connected 후 업로드 후 시리얼 모니터 확인

![KakaoTalk_20230526_152557023](https://github.com/HanTG03/Spoo/assets/104801221/e7e47668-c128-4b77-b45c-3f2531a622b8)

Add New topic 이름 입력 후 Qos:1로 설정

![KakaoTalk_20230526_152634911](https://github.com/HanTG03/Spoo/assets/104801221/94897696-0c42-4d2f-bcab-6720edab3b5e)

출력 확인

![KakaoTalk_20230526_152614923](https://github.com/HanTG03/Spoo/assets/104801221/728c03c2-0dca-464b-bcbc-a259cbe3fad6)

## 후기

MQTT를 처음 알고 사용해봤는데, 처음엔 연결이 까다로워 잘 안됐지만 
연결 후 온습도 데이터를 전송하는 방법이 생각보다 간단해서 
다른 곳에 활용성이 매우 클 것 같다고 느꼈다.