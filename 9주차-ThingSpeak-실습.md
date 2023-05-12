# **ThingSpeak 실습**

## ThingSpeak란?

ThingSpeak는 사용자가 인터넷 지원 장치와 통신할 수 있도록 Ruby로 작성된 오픈 소스 소프트웨어이다. 장치와 소셜 네트워크 웹사이트 모두에 API를 제공하여 데이터 액세스, 검색 및 데이터 로깅을 용이하게 한다.

## ThingSpeak 세팅

아두이노 라이브러리에 들어가서 ThingSpeak를 검색 후 다운로드한다.

![KakaoTalk_20230428_162812087](https://github.com/HanTG03/Spoo/assets/104801221/d921d14f-b4aa-42cb-bb65-905e93249ce4)

그 다음 Channel 버튼을 누른다.


![KakaoTalk_20230428_162715214](https://github.com/HanTG03/Spoo/assets/104801221/2fc89182-ccdf-4d8f-b760-13da8cffd8c3)

채널을 만들고 박스 2개를 체크하고 Hall Value와 Temperature를 적는다.

![KakaoTalk_20230428_162748170](https://github.com/HanTG03/Spoo/assets/104801221/ffcc9426-81fc-475c-97c0-818b71feb195)

그런 다음 다시 아두이노로 돌아가 코드를 입력한다

```
#include <ThingSpeak.h>
#include <WiFi.h>
const char* ssid = "와이파이이름";
const char* password = "비밀번호";
WiFiClient client;
unsigned long ch1_ID = 채널 ID;
const char* ch1_WriteKey = "API key 코드";
void setup() {
  Serial.begin(115200);
  delay(10);
  initWiFi();
  ThingSpeak.begin(client);
}
void loop() {
  int i;
  for (i = 0; i < 4; ++i)
  {
  ThingSpeak.writeField(ch1_ID, 1, i, ch1_WriteKey);
  delay(15000);
  }
}
void initWiFi() {
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.println(".");
  }
}
```

위에 와이파이이름과 비밀번호를 적고 밑에 채널에 들어가서 ID를 복사해온다.

![KakaoTalk_20230428_162914477](https://github.com/HanTG03/Spoo/assets/104801221/272da26b-2f33-4374-a147-507f9e347623)

API key 코드 또한 복사해온다.

![KakaoTalk_20230428_162925070](https://github.com/HanTG03/Spoo/assets/104801221/c7d12702-9d31-4af3-8eac-932b06215fc1)

## 아두이노 실행 결과

실행하고 결과값을 15초 이상 기다린다.

![KakaoTalk_20230428_162656339](https://github.com/HanTG03/Spoo/assets/104801221/362a44ee-7434-46af-a88e-a079c7a3f9b1)

이런식으로 결과값이 나오게 된다.

## 후기

코드를 쓰고 결과 값이 사이트에 나오는 걸 보고 굉장히 신기했고, 
이런식으로 결과를 사이트에서 바로 보게 된다면, 결과를 공유하기도 쉬워지고,
피드백 받기도 쉬워질 것 같아서 좋은 것 같았다.



