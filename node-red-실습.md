
**1. nodejs를 다운받는다.**

https://nodejs.org/ko

![image](https://user-images.githubusercontent.com/104801221/233653063-581af608-ae46-49f4-8444-b898efbbfa52.png)

18.16.0 LTS를 다운받는다.

**2. 관리자 권한으로 연 cmd 창에 명령어 입력**

1)node-red 다운받기
npm install -g –unsafe-perm node-red

2)node-red 실행하기
node-red

**3. 주소창에 “http://127.0.0.1:1880/”으로 접속**

**4. 테스트 해보기**

1)inject / debug 연결하고 배포하기 클릭

![image](https://user-images.githubusercontent.com/104801221/233654104-85771793-beb5-4054-b211-bc198336caf6.png)



2)팔렛트 관리에서 dashboard 다운받기

![image](https://user-images.githubusercontent.com/104801221/233654481-4a3b0768-9828-4501-9e86-4b0e6e8465ea.png)



3)slider / gauge 연결하고 배포하기 클릭 후 dashboard 들어가기


![image](https://user-images.githubusercontent.com/104801221/233655478-d4783b00-2918-4bd8-a419-7ab13986fd3f.png)




오류

dashboard 다운로드 후 slider / gauge 를 연결하고 tap & link 창에서 그룹을 따로 만들지 않고 연결하여 계속 오류가 났었다.  

![image](https://user-images.githubusercontent.com/104801221/233657067-1588b889-fdb2-4d25-a894-8f15f81d2428.png)


그룹을 만들고

![image](https://user-images.githubusercontent.com/104801221/233657177-36479920-73e7-4f24-9fa6-59e713be657b.png)


slider 와 gauge 의 그룹을 같은 곳으로 지정한다.

![image](https://user-images.githubusercontent.com/104801221/233657329-789f359c-f490-40b3-99a9-78a6d62892e1.png)


오류 없이 잘 실행된다.

## 
처음 써봤지만 생각보다 간단하고, 연결을 코드가 아닌 블럭과의 연결로 하니 복잡하지 않아 처음하기 어렵지 않았고, 
결과가 눈에 바로 보이니 흥미가 더 생기는 것 같았다.

