## Node-red와 MQTT 실습 순서

1. 코드를 입력한다.
```
#include <WiFi.h>
#include <EspMQTTClient.h>
#include <DHT.h>
#define DHTTYPE DHT11
DHT dht(13, DHTTYPE);
float temp1,humid1;
char temp[10];
char humid[10];
EspMQTTClient client(
"haneul", // WiFi ID
"00000001", // WiFi PW
"broker.mqtt-dashboard.com", // Host
"MQTT_TestClient", // Client ID
1883// Port
);
void setup()
{
Serial.begin(115200);
dht.begin();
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

2. MQTT 연동하고 확인한다.

![KakaoTalk_20230602_154055778](https://github.com/HanTG03/Spoo/assets/104801221/68f60979-d1d4-4109-bb37-4524b0986fa2)


![KakaoTalk_20230602_154108192](https://github.com/HanTG03/Spoo/assets/104801221/24274d2e-be4b-43ca-b6ec-71203f242e7b)

3. Node-red 실행한다.

![KakaoTalk_20230602_150957923](https://github.com/HanTG03/Spoo/assets/104801221/14ddb7c3-5edc-4d8f-a48e-eb380d946770)

3-1) 노드를 사진처럼 배치해준다.

![KakaoTalk_20230602_153751270](https://github.com/HanTG03/Spoo/assets/104801221/5bf393f2-14c0-4e61-8e01-ca2ac55ebb98)

3-2) mqtt in 설정을 사진처럼 해준다 (temp설정)

![image](https://github.com/HanTG03/Spoo/assets/104801221/dfcb8286-4ec7-4e64-bcd0-6271dff630ef)

3-3) mqtt in 설정을 사진처럼 하고 배포하기를 누른다.(humid설정)

![KakaoTalk_20230602_153518894](https://github.com/HanTG03/Spoo/assets/104801221/cf607166-ad03-4432-b600-49af05b625a1)

3-4) 접속됨을 확인한다.

4. 실습결과를 확인한다.

![KakaoTalk_20230602_153445062](https://github.com/HanTG03/Spoo/assets/104801221/62cd6f97-f0cf-4835-a55d-2cb85b05e969)

![KakaoTalk_20230602_153456819](https://github.com/HanTG03/Spoo/assets/104801221/706c1f2c-9711-4507-9887-27e383e53fb9)

## 실습후기

아두이노로 ESP32를 이용하여 온습도값을 받고, MQTT로 받고 Node-RED로 전송하여 
결과값을 나타내는게 신기했고, 이것들이 나중에 굉장히 편리하고 유용한 기능이
될 것 같아 흥미로웠습니다.








