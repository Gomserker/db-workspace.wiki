## 1. Result Set에서 이동  
Java에서 작업을 할때는 Result Set에서 하나씩 접근해서 작업을 해야한다. executeQuery 메소드로 반환된 ResultSet 객체에는 Select 문으로 추출된 모든 레코드가 들어가 있는데, 문제는 사용자는 한 번에 하나의 레코드에만 접근할 수 있다는 것이다. 이때 사용자에게는 **커서**라는 포인터가 제공되는데, 이 커서를 움직이는 다양한 메소드가 있다.  
* close()  
Result Set을 닫는다.  
* last()  
커서를 마지막 레코드로 옮긴다.  
* getRow()  
현재 레코드 번호를 얻는다.  
* next()  
다음 레코드로 이동한다.  
* previous()  
이전 레코드로 이동한다.  
* absolute(int row)  
지정된 row로 커서를 이동한다.  
* isFirst()  
커서가 첫 레코드에 있으면 true를 반환한다.  
* isLast()  
커서가 마지막 레코드에 있으면 true를 반환한다.  

## 2. Result Set 처리  
커서를 이동한 뒤엔 해당 레코드에서 컬럼의 값을 추출해야 하는데, 이때도 다양한 메소드를 사용할 수 있다. 수가 많아 몇 가지 정도만 작성하지만, 결국 어떤 타입의 자료형을 사용하느냐이다.  
* getBoolean()  
지정된 컬럼의 값을 boolean 타입으로 반환  
* getDouble()  
지정된 컬럼의 값을 double 타입으로 반환  
* getInt()  
지정된 컬럼의 값을 int 타입으로 반환  
* getString()  
지정된 컬럼의 값을 String 타입으로 반환  

[예시](https://github.com/Gomserker/db-workspace/wiki/SQL-Day-03)의 3번 항목에 있는 테이블을 활용한다고 가정하면, 사용 방법은 다음과 같다.  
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

        System.out.println(rs.getString("d_name"));
        System.out.println(rs.getInt("d_age"));
    }
}  
```  
### 2.1 전체 레코드 조회하는 법 - while 활용  
1번 항목에서 한 번에 하나의 레코드에만 접근할 수 있다고 했는데, 작업 중에 전체 조회를 해야할 때가 있을 것이다. 그럴때는 커서 이동을 반복문으로 묶어주면 된다.  
```java  
while(rs.next()) {
    System.out.println(rs.getString("d_name"));
    System.out.println(rs.getInt("d_age"));
    System.out.println("-----------");
    }
rs.close();
st.close();
```  

## 3. 레코드 추가, 수정, 삭제  (Create, Update, Delete)
레코드를 추가, 수정, 삭제 하려면 excuteUpdate() 메소드를 사용해야 한다.  
> executeQuery() : Read(select) 할 때  
> executeUpdate() : Create(insert into), Update(update), Delete(delete) 할 때  

또한, ResultSet 클래스도 사용하지 않는다. ResultSet은 문자 그대로 결과 집합이기 때문에 조회를 해야할 때만 사용하기 때문이다.  
```java  
(상략)  
String sql = "insert into db_test values (db_test_seq.nextval, 'Tina', 24);
    if(st.executeUpdate(sql) == 1) {
        System.out.println("new item updated");
    } else {
        System.out.println("update failed");
    }

    st.close();
    con.close();
  }
}
```  
### 3.1 헬게이트의 시작 - Java에서 데이터값을 입력받아 테이블에 추가하기  
```java
Scanner input = new Scanner(System.in);

System.out.print("이름 : ");
String name = input.next();
System.out.print("나이 : ");
int age = input.nextInt();

Statement st = con.createStatement();

String sql = "insert into db_test values (db_test_seq.nextval, '" + name + "', " + age + ")";
    if(st.executeUpdate(sql) == 1) {
        System.out.println("new item updated");
    } else {
        System.out.println("update failed");
    }
    st.close();
    con.close();
  }
}
```  
Java에서 데이터를 입력받아 레코드를 추가하려면 sql문에 Scanner로 생성된 객체를 담은 변수명을 입력하면 된다. 하지만, 여기서 애로사항이 꽃피는데, SQL문법과 Java문법을 동시에 준수해야하기 때문에 각 변수명을 입력할때 자료형에 따라 **'" + 문자열 변수명 + "', " + 정수(실수)형 변수명 + "** 이런 식으로 따옴표가 쏟아지게 된다. db_test 테이블처럼 컬럼의 갯수가 적은 경우에는 상관이 없지만, 컬럼의 갯수가 늘어나게 된다면 일일이 다 확인해야한다는 문제가 발생한다. 하지만, 이런 헬게이트를 타개할 방법 또한 있다. 
### 3.2 솟아날 구멍 - PreparedStatement  
PreparedStatement 클래스를 사용하면 printf를 사용할때 처럼 Scanner로 생성된 객체를 담은 변수가 들어갈 자리를 미리 지정해둘 수 있다. 사용 방법은 다음과 같다.  
```java
        String sql = "insert into db_test values (db_test_seq.nextval, ?, ?)";

	System.out.print("이름 : ");
	String name = input.next();	
	System.out.print("나이 : ");
        int age = input.nextInt();

        PreparedStatement pre_st = con.prepareStatement(sql);
        pre_st.setString(1, name);
        pre_st.setInt(2, age);

        if(pre_st.executeUpdate() == 1) {
			System.out.println("new item updated");
		} else {
			System.out.println("update failed");
		}
		
		pre_st.close();
		con.close();
	}
}
```
SQL문을 작성하고, 입력받은 데이터를 받은 변수를 추가할 자리에 ?를 넣는다. 그리고 PreparedStatement 변수 = con.prepareStatement(SQL문 변수); 를 작성한 다음에, 변수명.set자료형(위치, 변수명)을 입력하면, ? 자리에 해당 변수가 컴파일 단계에서 추가된다. 또한 PreparedStatement를 사용할때는 기존에 사용하던 Statement 문을 사용하지 않으므로, 그에 맞게 전체 코드를 수정할 필요가 있다.