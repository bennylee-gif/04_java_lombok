# Java Lombok · 계좌 모델과 JDBC

계좌 객체에 Lombok을 적용하고, MySQL에서 조회한 계좌로 검색·출금 조건·집계를 실습하는 Gradle 프로젝트입니다. 실행 진입점마다 필요한 데이터가 다릅니다.

## 실행 예제

| 진입점 | 하는 일 | 데이터 |
| --- | --- | --- |
| [org.example.Main](src/main/java/org/example/Main.java) | 전체 필드 또는 필수 필드 생성자로 계좌를 만들고 접근자, `toString`, `hashCode`, `equals`를 비교합니다. | 코드 안의 예제 객체 |
| [org.example.JDBCTest](src/main/java/org/example/JDBCTest.java) | MySQL의 `account`를 읽고 컬럼 번호와 컬럼 이름을 이용한 `ResultSet` 접근을 확인합니다. | 로컬 MySQL |
| [oop3.PracticeWithJDBC](src/main/java/oop3/PracticeWithJDBC.java) | 계좌번호로 조회해 존재 여부를 `Optional`로 표현하고, 출금 조건을 검사하며, 상태가 정상이 아닌 계좌와 적금 잔액 합계를 출력합니다. | 로컬 MySQL |

[org.example.Account](src/main/java/org/example/Account.java)의 계좌번호는 `final`입니다. `@RequiredArgsConstructor`와 `@AllArgsConstructor`를 비교할 수 있으며 `@ToString.Exclude`가 잔액을 문자열 출력에서 제외합니다. JDBC 실습 쪽은 조회 결과를 별도 `record Account`로 변환합니다.

`oop3`의 출금 예시는 계좌 없음·지급정지·잔액 부족을 사용자 정의 예외로 나타내고, 성공 시 차감한 잔액을 계산해 표시합니다. DB에서는 계좌를 조회하는 SQL을 실행합니다. [PracticeStart](src/main/java/oop3/PracticeStart.java), [Practice1Before](src/main/java/oop3/Practice1Before.java), [PracticeAll](src/main/java/oop3/PracticeAll.java)은 주석으로 남겨 둔 비교용 예제입니다.

## 빌드와 실행

JDK 21을 준비하고 저장소 루트에서 Windows의 `.\gradlew.bat build` 또는 Bash의 `./gradlew build`를 실행합니다. [build.gradle](build.gradle)은 MySQL Connector/J 8.0.33과 Lombok 1.18.48을 선언합니다.

IDE에서 Gradle 프로젝트를 열고 위 표의 `main`을 선택합니다. Lombok 예제는 `org.example.Main`에서 바로 시작할 수 있습니다. JDBC 예제는 로컬 MySQL의 `bankdb` 스키마와 `account` 테이블이 필요합니다. `PracticeWithJDBC`는 `account_no`, `account_type`, `balance`, `status` 열을 읽으므로 해당 열과 실습 데이터를 준비하고, [DBUtil](src/main/java/oop3/DBUtil.java) 또는 `JDBCTest`의 연결 값을 로컬 환경에 맞춥니다.
