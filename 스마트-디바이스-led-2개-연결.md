실습 led 연결 방법

***

![KakaoTalk_20230324_163030985](https://user-images.githubusercontent.com/104801221/227454756-46457975-c22d-4219-85c5-7d6e5299ed21.jpg)


실습 코드

```arduino

int LED1_PIN = 22;   // 첫 번째 LED 연결 핀
int LED2_PIN = 14;   // 두 번째 LED 연결 핀

void setup() {
  pinMode(LED1_PIN, OUTPUT);  // 첫 번째 LED 핀 출력으로 설정
  pinMode(LED2_PIN, OUTPUT);  // 두 번째 LED 핀 출력으로 설정
}

void loop() {
  digitalWrite(LED1_PIN, HIGH); // 첫 번째 LED 켜기
  digitalWrite(LED2_PIN, LOW);  // 두 번째 LED 끄기
  delay(1000);                  // 1초 대기
  digitalWrite(LED1_PIN, LOW);  // 첫 번째 LED 끄기
  digitalWrite(LED2_PIN, HIGH); // 두 번째 LED 켜기
  delay(1000);                  // 1초 대기
}

```


실습 영상

***

https://user-images.githubusercontent.com/104801221/227454484-1d184eee-5774-4051-a836-b26854e69f29.mp4



