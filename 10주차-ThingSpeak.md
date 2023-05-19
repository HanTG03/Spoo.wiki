## 10주차 실습

DHT11을 이용하여 ThingSpeak에 결과값 보내기

우선 ESP32에 DHT11을 연결한다.

![KakaoTalk_20230519_155803375](https://github.com/HanTG03/Spoo/assets/104801221/f945d1f4-908c-4a4d-b82f-bca61beecc95)

연결한 후 아두이노에 코드를 입력한다.

```
#include <WiFi.h>
#include <WiFiClient.h>
#include <DHT.h>

#define WIFI_SSID "플립3"
#define WIFI_PASSWORD "a1234567"

#define DHT_PIN 13 // DHT11 센서 연결 핀
#define DHT_TYPE DHT11

#define THINGSPEAK_SERVER "api.thingspeak.com"
#define THINGSPEAK_API_KEY "RC5UB1J360Y576E3"
#define THINGSPEAK_CHANNEL_ID "2154917"

DHT dht(DHT_PIN, DHT_TYPE);

WiFiClient client;

void setup() {
  Serial.begin(115200);

  WiFi.begin(WIFI_SSID, WIFI_PASSWORD);

  while (WiFi.status() != WL_CONNECTED) {
    delay(1000);
    Serial.println("Connecting to WiFi...");
  }

  Serial.println("Connected to WiFi!");

  dht.begin();
}

void loop() {
  float temperature = dht.readTemperature(); // 온도 읽기
  float humidity = dht.readHumidity(); // 습도 읽기

  if (isnan(temperature) || isnan(humidity)) {
    Serial.println("Failed to read from DHT sensor!");
    return;
  }

  Serial.print("Temperature: ");
  Serial.print(temperature);
  Serial.print(" °C, Humidity: ");
  Serial.print(humidity);
  Serial.println(" %");

  if (client.connect(THINGSPEAK_SERVER, 80)) {
    String data = String("field1=") + String(temperature) +
                  "&field2=" + String(humidity);

    String request = String("POST /update HTTP/1.1\n") +
                     "Host: " + String(THINGSPEAK_SERVER) + "\n" +
                     "Connection: close\n" +
                     "X-THINGSPEAKAPIKEY: " + String(THINGSPEAK_API_KEY) + "\n" +
                     "Content-Type: application/x-www-form-urlencoded\n" +
                     "Content-Length: " + String(data.length()) + "\n\n" +
                     data;

    client.print(request);

    Serial.println("Sending data to ThingSpeak...");

    delay(2000); // ThingSpeak 서버에 전송을 위해 충분한 지연 시간

    client.stop();
  }
  else {
    Serial.println("Failed to connect to ThingSpeak!");
  }

  delay(5000); // 5초마다 전송
}
```

ThingSpeak로 들어가 My Channel에 들어간 후 온습도에 위젯을 추가한다.

![KakaoTalk_20230519_154829227](https://github.com/HanTG03/Spoo/assets/104801221/f705547d-97a6-4be5-9703-a16f224cc9fb)

그러면 이러한 결과가 나온다.

## 후기

결과값을 눈으로 바로 볼 수 있어서 좋은 것 같다.
처음엔 연결하기 힘들었지만 익숙해지니 연결도 쉬워져 좋은 방식인 것 같다.



