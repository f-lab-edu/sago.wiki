- Business Rule이나 기술 이슈 해결 과정을 기록하는 페이지입니다.
- 그 외 프로젝트 기술 명세서도 작성하였으니 참고하시기 바랍니다.

# Specification
- Java11
- Spring Boot v.2.5.6
- Gradle v.7.2
- MySQL v.8.0.27
- Redis v.6.2.6
- Jenkins LTS 2.303.3
- 브랜치 전략: Git flow + Github flow

# Business Rule
- [회원전용 서비스](https://github.com/f-lab-edu/sago/wiki/%EC%A0%84%EC%9A%A9%ED%9A%8C%EC%9B%90-%EC%84%9C%EB%B9%84%EC%8A%A4)
- 실시간 채팅 및 경매 서비스
- 경매 거래 결제 서비스

# Resolving issues
### 데이터베이스
- [MySQL 데이터베이스 보안 설정](https://github.com/f-lab-edu/sago/wiki/MySQL-%EB%8D%B0%EC%9D%B4%ED%84%B0%EB%B2%A0%EC%9D%B4%EC%8A%A4-%EB%B3%B4%EC%95%88-%EC%84%A4%EC%A0%95)
- [장애 대응을 위한 Master-Slave 전략](https://github.com/f-lab-edu/sago/wiki/%EC%9E%A5%EC%95%A0-%EB%8C%80%EC%9D%91%EC%9D%84-%EC%9C%84%ED%95%9C-Master-Slave-%EC%A0%84%EB%9E%B5)
- SSL 인증서 등록

### Spring Boot
- [HTTP 인증(authentication)을 위한 JWT(Jason Web Token) 전략](https://github.com/f-lab-edu/sago/wiki/HTTP-%EC%9D%B8%EC%A6%9D(Authentication)-%EC%A0%84%EB%9E%B5)
- [Spring Security 연동한 JWT 토큰 생성](https://github.com/f-lab-edu/sago/wiki/Spring-Security-%EC%97%B0%EB%8F%99%ED%95%9C-JWT-%ED%86%A0%ED%81%B0-%EC%83%9D%EC%84%B1)

### 소스코드
- Java 8 람다식, API 활용을 통한 클린 Java Code 지향
- TDD로 인한 지속적인 코드 리팩토링 진행

### 기타
- [Valut 활용한 프로젝트 admin 계정정보보호](https://github.com/f-lab-edu/sago/wiki/Valut-%ED%99%9C%EC%9A%A9%ED%95%9C-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-admin-%EA%B3%84%EC%A0%95%EC%A0%95%EB%B3%B4%EB%B3%B4%ED%98%B8)