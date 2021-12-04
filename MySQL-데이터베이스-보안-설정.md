# 접속 url 도메인 설정
- 프로젝트를 진행하면서 `jdbc:mysql://localhost:3306` , `jdbc:mysql://101.120.1.2:3306`와 같은 IP 주소를 환경 설정 파일(.yml, .properties)에 직접적으로 노출하게 되면 해킹으로부터 취약할 수 있습니다.(포트 스캐닝을 통한 취약점 공격으로 DB 서버 다운의 우려가 있음) 이런 이유로, 다음과 같이 DB 접속 URL IP주소를 도메인 네임 등록 업체인 `가비아`에서 도메인 네임을 발급받아 등록하였습니다. 등록 과정은 다음과 같습니다.

   > 먼저, 가비아에서 사용하고자 하는 도메인 네임이 사용 가능한지 확인합니다.
<div align="center">
   <img width="1050" alt="Screen Shot 2021-12-04 at 5 14 15 PM" src="https://user-images.githubusercontent.com/15176192/144702674-769df6cb-0993-4a92-b1cf-e2671d9f85d8.png" />
</div>

***

# SSL 인증서 등록