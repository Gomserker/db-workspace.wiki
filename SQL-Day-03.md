## 1. JDBC란?  
**JDBC(Java DataBase Connectivity)**. 데이터베이스에 연결해서 데이터베이스 안의 데이터를 검색하고 데이터를 변경할 수 있게 한다.  
## 2. JDBC를 이용한 데이터베이스의 사용 절차.  
1. URL로 지정된 JDBC 드라이버를 로드(객체화)한다.
2. 사용자 이름과 패스워드로 데이터베이스에 연결한다.  
3. SQL 문장을 작성해서 전송하고, 실행한다. 이 결과로 생성되는 결과 집합(Result set)을 얻는다.  
4. Result set을 화면에 표시하거나 처리한다. 사용이 끝나면 close()로 닫아준다.  
### 2.1 JDBC 드라이버 로드(적재, 객체화)  
드라이버 클래스를 등록해 프로그램 안으로 드라이버 클래스 파일을 로드해야한다.  
Class 클래스의 forName() 이라는 메소드를 사용한다.  
```java  
Class.forName("oracle.jdbc.driver.OracleDriver");
```
forName() 메소드는 ClassNotFoundException이 발생할 수 있기 때문에, throw를 선언하거나 try/catch 블록을 사용한다.  
### 2.2 데이터베이스 연결(연결 객체 얻기)  
드라이버가 로드 되었으면 드라이버를 통해 데이터베이스 시스템과 연결할 수 있다. 연결하기 위해서는 DriverManager 클래스의 Static 메소드인 getConnection()을 호출해야하는데, 이 메소드를 통해 연결이 확립되고, 매개변수로 **데이터베이스의 URL, 사용자의 ID, 사용자의 Password**를 요구한다. 사용법은 다음과 같다.  
```java
        String url = "jdbc:oracle:드라이버:@호스트명:포트번호:SID(식별자)";
        String id = "id";
        String pw = "pw";

        Connection con = DriverManager.getConnection(url, id, pw);

사용 예제
        String url = "jdbc:oracle:thin:@localhost:1521:xe";
        String id = "gom";
        String pw = "gom123!";

        Connection con = DriverManager.getConnection(url, id, pw);
    }
}
```
### 2.3 SQL 문장 실행(실행 도구(interface) 생성)  
```java
Statement st = con.createStatement();
```  

### 2.4 결과 얻어내기(SQL 문장 생성과 실행)  
```java
String 변수명 = "SQL 문장"; // SQL 문장 생성
ResultSet rs = st.executeQuery(변수명);

사용 예시  
```java
Statement stm = con.createStatement();  
String qry = "select * from db_test order by d_name";
ResultSet rs = stm.executeQuery(qry);
```  

## 3. JDBC를 이용한 데이터베이스의 사용 예시  
```sql 
--예시 테이블 작성
create table db_test(
	d_no number(2) primary key,
	d_name varchar2(20char) not null,
	d_age varchar2(2) not null
);

create sequence db_test_seq;

insert into db_test values (db_test_seq.nextval, 'mike', 20);
insert into db_test values (db_test_seq.nextval, 'jake', 25);
insert into db_test values (db_test_seq.nextval, 'luke', 30);
insert into db_test values (db_test_seq.nextval, 'matt', 24);

select * from db_test; --테이블 확인용
```
```java
import java.sql.*; // 작성의 편의를 위해 와일드카드 사용

public class DB {
    public static void main(String[] args) throws ClassNotFoundException, SQLExcption {

        Class.forName("oracle.jdbc.driver.OracleDriver");

        String url = "jdbd:oracle:thin:@localhost:1521:xe";
        String id = "gom";
        String pw = "gom123!";

        Connection con = DriverManager.getConnection(url, id, pw);
        Statement st = con.createStatement();

        String sql_test = "select * from db_test where d_age >= 25";
        ResultSet rs = st.executeQuery(sql_test);
    }
}
```