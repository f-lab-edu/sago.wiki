- Business Rule이나 기술 이슈 해결 과정을 기록하는 페이지입니다.
- 그 외 프로젝트 기술 명세서, 컨벤션도 작성하였으니 참고하시기 바랍니다.

# Specification
- Java11
- Spring Boot v.2.5.6
- Gradle v.7.2
- MySQL v.8.0.27
- Jenkins LTS 2.303.3
- jUnit5
- Mockito Framework
- Redis pub/sub
- 브랜치 전략: Git flow + Github flow

# Commit Convention
- `feat : 새로운 기능에 대한 커밋`
- `fix : 버그 수정에 대한 커밋`
- `build : 빌드 관련 파일 수정에 대한 커밋`
- `chore : 그 외 자잘한 수정에 대한 커밋`
- `ci : CI관련 설정 수정에 대한 커밋`
- `docs : 문서 수정에 대한 커밋`
- `style : 코드 스타일 혹은 포맷 등에 관한 커밋`
- `refactor :  코드 리팩토링에 대한 커밋`
- `test : 테스트 코드 수정에 대한 커밋`

# Business Rule
- [회원전용 서비스](https://github.com/f-lab-edu/sago/wiki/%08%ED%9A%8C%EC%9B%90%EC%A0%84%EC%9A%A9-%EC%84%9C%EB%B9%84%EC%8A%A4)
- [실시간 채팅 및 경매 서비스](https://github.com/f-lab-edu/sago/wiki/%EC%8B%A4%EC%8B%9C%EA%B0%84-%EC%B1%84%ED%8C%85-%EB%B0%8F-%EA%B2%BD%EB%A7%A4-%EC%84%9C%EB%B9%84%EC%8A%A4)
- [경메 거래 결제 서비스](https://github.com/f-lab-edu/sago/wiki/%EA%B2%BD%EB%A7%A4-%EA%B1%B0%EB%9E%98-%EA%B2%B0%EC%A0%9C-%EC%84%9C%EB%B9%84%EC%8A%A4)

# Technical Issues
### 데이터베이스
- [MySQL 데이터베이스 보안 설정](https://github.com/f-lab-edu/sago/wiki/MySQL-%EB%8D%B0%EC%9D%B4%ED%84%B0%EB%B2%A0%EC%9D%B4%EC%8A%A4-%EB%B3%B4%EC%95%88-%EC%84%A4%EC%A0%95)

### Spring Boot
- HTTP 인증(authentication)을 위한 Spring Security + JWT(Jason Web Token) 전략 👉 [Click](https://medium.com/@pranne1224/http-%EC%9D%B8%EC%A6%9D-authentication-%EC%9D%84-%EC%9C%84%ED%95%9C-spring-security-jwt-jason-web-token-%EC%A0%84%EB%9E%B5-5fb4a2ee2bbe)
- @Transactional 어노테이션 성능에 따른 Service 로직 리팩토링
- 클러스터링을 고려한 배치 시스템 구현(with Quartz) 👉 Click

### 소스코드
- Java 8 람다식, API 활용을 통한 클린 Java Code 지향
- TDD로 인한 지속적인 코드 리팩토링 진행 👉 Click

### 기타
- [Vault 활용한 프로젝트 admin 계정정보보호](https://github.com/f-lab-edu/sago/wiki/Vault-%ED%99%9C%EC%9A%A9%ED%95%9C-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-admin-%EA%B3%84%EC%A0%95%EC%A0%95%EB%B3%B4%EB%B3%B4%ED%98%B8)
- 프로젝트 CI 환경 구축 👉 [Click](https://medium.com/@pranne1224/%EA%B2%BD%ED%97%98-naver-cloud-platform-jenkins-%EC%97%B0%EB%8F%99%ED%95%98%EA%B8%B0-36d18c75f258)
- [Naver Cloud Platform MySQL 5.7 CharacterSet & Collation 설정](https://github.com/f-lab-edu/sago/wiki/Naver-Cloud-Platform-MySQL-5.7-CharacterSet-&-Collation-%EC%84%A4%EC%A0%95)
- TLS 네트워크 구축을 위한 SSL 인증서 등록 👉 Click
- 회원정보 Format Validation을 위한 정규식 적용
- 프로젝트 확장을 고려한 Template Engine 적용
- Jenkins + Docker 자동 배포 적용 👉 [Click](https://medium.com/@pranne1224/%EA%B2%BD%ED%97%98-jenkins-docker-%EC%9E%90%EB%8F%99-%EB%B0%B0%ED%8F%AC-%EC%9D%B4%EC%95%BC%EA%B8%B0-8bbbca659968?p=8bbbca659968)