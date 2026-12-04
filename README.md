# Spring Data JPA 실습

게시글 CRUD API(저장, 조회, 수정, 삭제)를 직접 만들어 보는 실습용 프로젝트입니다.
기본 세팅은 끝나 있으니, 실습 자료를 보면서 파일 4개(`Post`, `PostRepository`, `PostService`, `PostController`)만 만들면 됩니다.

## 준비물

- IntelliJ IDEA
- JDK 17 이상 (없으면 IntelliJ에서 File → Project Structure → SDK → Download JDK로 받을 수 있어요)

## 시작하기

1. IntelliJ 첫 화면에서 **Get from VCS**(또는 File → New → Project from Version Control)를 누르고 아래 주소를 붙여 넣습니다.

   ```
   https://github.com/rlochaee/SpringDataJPA.git
   ```

2. 프로젝트가 열리면 오른쪽 아래에 Gradle 로딩이 끝날 때까지 기다립니다. 처음엔 몇 분 걸릴 수 있어요.
3. `src/main/java/com/example/board/BoardApplication.java`를 열고 ▶ 버튼으로 실행합니다.
4. 콘솔에 `Started BoardApplication`이 보이면 준비 끝!

## 들어 있는 것

| 항목 | 내용 |
| --- | --- |
| Spring Boot | 4.2.0 |
| Java | 17 |
| 의존성 | Spring Web, Spring Data JPA, H2 Database, Lombok, Swagger(springdoc) |
| DB | H2 메모리 DB (서버를 끄면 데이터가 사라져요) |

## 주소 모음

- Swagger: http://localhost:8080/swagger-ui/index.html (API를 버튼으로 테스트할 수 있어요)
- H2 콘솔: http://localhost:8080/h2-console
  - JDBC URL: `jdbc:h2:mem:testdb`
  - User Name: `sa`, Password: 비워 두기
