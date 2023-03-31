1번 실습 DHT11 출력

연결 방법
![KakaoTalk_20230331_160225911](https://user-images.githubusercontent.com/104801221/229047394-d64ae862-b54c-4deb-b6c6-aef82591b5bc.jpg)

시리얼 모니터
```arduino
#include "DHT.h"
#define DHTPIN 13
#define DHTTYPE DHT11
DHT dht(DHTPIN, DHTTYPE);

void setup(){
  Serial.begin(9600);
  dht.begin();
}

void loop(){
  Serial.print(F("Hum: "));
  Serial.print(dht.readHumidity());
  Serial.print(F(" % "));
  Serial.print(F("Temp: "));
  Serial.print(dht.readTemperature());
  Serial.println(F(" *C "));
  delay(2000);
}
```

![image](https://user-images.githubusercontent.com/104801221/229047172-352ec9b3-6e6d-4644-b95f-4d38f2ecc5e6.png)

시리얼 플로터 (tem)
```arduino
#include "DHT.h"
#define DHTPIN 13
#define DHTTYPE DHT11
DHT dht(DHTPIN, DHTTYPE);

void setup(){
  Serial.begin(9600);
  dht.begin();
}

void loop(){
  // Serial.print(F("Hum: "));
  // Serial.print(dht.readHumidity());
  // Serial.print(F(" % "));
  // Serial.print(F("Temp: "));
  // Serial.print(dht.readTemperature());
  // Serial.println(F(" *C "));
   Serial.println(dht.readTemperature());
  delay(2000);
}
```
![image](https://user-images.githubusercontent.com/104801221/229047839-6f9e2e2e-fc66-46a4-b304-622cef3edd78.png)

시리얼 플로터 (hum)
```arduino
#include "DHT.h"
#define DHTPIN 13
#define DHTTYPE DHT11
DHT dht(DHTPIN, DHTTYPE);

void setup(){
  Serial.begin(9600);
  dht.begin();
}

void loop(){
  // Serial.print(F("Hum: "));
  // Serial.print(dht.readHumidity());
  // Serial.print(F(" % "));
  // Serial.print(F("Temp: "));
  // Serial.print(dht.readTemperature());
  // Serial.println(F(" *C "));
   Serial.println(dht.readHumidity());
  delay(2000);
}
```
![image](https://user-images.githubusercontent.com/104801221/229048313-d94b8f77-5cdd-4a10-9750-f4a47441867b.png)



2번 실습 LCD "Hellow World" 출력

연결 사진
![KakaoTalk_20230331_154029165](https://user-images.githubusercontent.com/104801221/229043199-47033c51-f95b-4443-a6dc-b67e69a4003e.jpg)

실습 코드 (오류)
![image](https://user-images.githubusercontent.com/104801221/229043285-28ec6e64-fdb0-44dd-b896-d4311c4e654a.png)

수정(LCD마다 고유 주소가 달랐다.)
![image](https://user-images.githubusercontent.com/104801221/229043393-e97b3133-edde-44b8-bf26-f7215a8fa257.png)

"Hellow World" 출력

https://user-images.githubusercontent.com/104801221/229043457-c8c266bf-9b14-45a2-b451-b3d44ee4d3a7.mp4

3번 실습 LCD 온습도 출력
연결 사진은 2번 실습과 똑같습니다.

실습 코드
```arduino
#include "DHT.h"
#define DHTPIN 13
#define DHTTYPE DHT11
DHT dht(DHTPIN, DHTTYPE);

#include <LiquidCrystal_I2C.h>
#include <Wire.h>
unsigned long delayTime;

int lcdColumns = 16;
int lcdRows = 2;
LiquidCrystal_I2C lcd(0x3F, lcdColumns, lcdRows);

void setup() {
  Serial.begin(9600);
  lcd.init();
  lcd.backlight();
  dht.begin();
}

void loop() {
  delay(1000);
  printValues();
}

void printValues() {
  lcd.setCursor(0,0);
  lcd.print(F("Hum: "));
  lcd.print(dht.readHumidity());
  lcd.print(F(" % "));
  lcd.setCursor(0, 1);
  lcd.print(F("Temp: "));
lcd.print(dht.readTemperature());
lcd.print(F(" *C "));
delay(2000);
lcd.clear();
}
```

성공영상

https://user-images.githubusercontent.com/104801221/229045609-6d2ab929-8dfc-47f8-bfa0-e6d0ed5c0497.mp4




