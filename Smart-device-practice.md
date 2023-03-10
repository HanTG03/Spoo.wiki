Tools에서 Board esp32에서 esp32 Dev Module 선택

포트 확인이 안되어서 따로 설치하여 연결

`int LED_BUILTIN = 2;`

`void setup() {`
  `pinMode(LED_BUILTIN, OUTPUT);`
`}`
`void loop() {`
  `digitalWrite(LED_BUILTIN, HIGH);`
  `delay(200);`
  `digitalWrite(LED_BUILTIN, LOW);`
  `delay(200);`
`}`

코드 입력

성공 영상
https://user-images.githubusercontent.com/104801221/224249298-c7dab130-e4b9-4970-900e-0fb84b327541.mp4
