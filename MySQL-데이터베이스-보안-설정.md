# 접속 url 도메인 설정
- 프로젝트를 진행하면서 `jdbc:mysql://localhost:3306` , `jdbc:mysql://101.120.1.2:3306`와 같은 IP 주소를 환경 설정 파일(.yml, .properties)에 직접적으로 노출하게 되면 해킹으로부터 취약할 수 있습니다.(포트 스캐닝을 통한 취약점 공격으로 DB 서버 다운의 우려가 있음) 이런 이유로, 다음과 같이 DB 접속 URL IP주소를 도메인 네임 등록 업체인 `가비아`에서 도메인 네임을 발급받아 등록하였습니다. 등록 과정은 다음과 같습니다.

>   > 먼저, 가비아에서 사용하고자 하는 도메인 네임이 사용 가능한지 확인합니다.
<div align="center">
   <img width="1050" alt="Screen Shot 2021-12-04 at 5 14 15 PM" src="https://user-images.githubusercontent.com/15176192/144702674-769df6cb-0993-4a92-b1cf-e2671d9f85d8.png" />
</div>
<br>

>   > 해당 도메인 네임 사용이 가능하다면 프로젝트 규모를 고려하여 적절한 서비스를 구독합니다.
<div align="center">
<img width="1050" alt="Screen Shot 2021-12-04 at 5 27 46 PM" src="https://user-images.githubusercontent.com/15176192/144703000-d24f6bac-090c-4bd2-b336-012eb267041a.png">
</div>
<br>

>   > 등록한 도메인 네임을 활용하기 위하여 Naver Cloud Platform 콜솔에서 해당 서비스 서버에 도메인 네임을 등록해줍니다.
<div align="center">
<img width="880" alt="Screen Shot 2021-12-04 at 5 32 46 PM" src="https://user-images.githubusercontent.com/15176192/144703306-17025259-10b4-45fb-9d6a-8d4ec1b0621d.png"/>
<img width="500" alt="Screen Shot 2021-12-04 at 5 33 04 PM" src="https://user-images.githubusercontent.com/15176192/144703206-43581617-7b19-47f9-b01c-a07df44d62c3.png" />
<img width="300" alt="Screen Shot 2021-12-04 at 5 33 19 PM" src="https://user-images.githubusercontent.com/15176192/144703232-2cff18a6-eddb-4b96-af78-2a25d59c1bdc.png" align="top" />
</div>
<br>

>   > 도메인 등록 후 해당 도메인의 레코드를 추가하여 사용하고자 하는 호스트 네임을 가진 도메인을 사용할 수 있도록 설정해줍니다.
<div align="center">
<img width="880" alt="Screen Shot 2021-12-04 at 5 33 47 PM" src="https://user-images.githubusercontent.com/15176192/144703375-71120f58-a4ab-4d3a-bdfa-796a584c906d.png"/>
<img width="500" alt="Screen Shot 2021-12-04 at 5 34 05 PM" src="https://user-images.githubusercontent.com/15176192/144703389-f89e9980-6528-431e-bc4a-0b8a887745a4.png"/>
</div>
<br>

- 결과적으로, 운영 Database 접근 URL 주소로 `jdbc:mysql://server.sagogaja.com:3306`으로 설정하였습니다. 이와 같은 DB 접속 URL 도메인 네임 설정을 통해 안정적 DB 서버 운영을 기대할 수 있을 것으로 판단합니다.


***

# SSL 인증서 등록