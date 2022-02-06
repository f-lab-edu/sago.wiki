프로젝트 진행 시점 기준, Naver Cloud Platform에서 제공하는 MySQL 버전은 아래와 같이 `v.5.7`

<img width="213" alt="Screen Shot 2022-02-06 at 3 59 27 PM" src="https://user-images.githubusercontent.com/15176192/152670835-cb95ad98-12e7-4124-9273-e096c7c98d17.png">

---

해당 버전의 default CharacterSet으로는 확인해보니 `latin1`
<br>
따라서, 아래와 같은 명령어로 database를 생성해야 다양한 문자열 지원 및 정렬이 가능함.
<br>
`CREATE DATABASE mydatabase CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;`
<br>
자세한 사항은 [여기](https://dba.stackexchange.com/questions/76788/create-a-mysql-database-with-charset-utf-8/152383#152383)를 참조해주시기 바랍니다.