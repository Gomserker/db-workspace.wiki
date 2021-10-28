## 1. SQL이란?
**Structured Query Language**. DB를 제어하는 언어다. 이번 과정에서 배우는 SQL은 Oracle SQL이다. MySQL이나 기타 다른 SQL과 크게 다르지는 않다.  


## 2. SQL에서의 CRUD.  
CRUD란 데이터베이스에서 데이터의 생성, 확인, 갱신, 삭제를 의미한다. (Create, Read, Update, Delete)  
Oracle SQL에서 데이터베이스를 생성하는 명령어를 통해 하나씩 확인해 보자.  

### 2.1 테이블 생성  
```
create table 테이블명(
    필드명1 자료형(길이),
    필드명2 자료형(길이),
    필드명3 자료형(길이)
);  
```
create table을 통해 테이블을 생성할 수 있다. 자료형 및 필드 생성시 옵션이 있다.  

#### 2.1.1 자료형  
* 문자  
char(길이) : 불변
varchar2(길이) : 가변, 남는 길이는 자동으로 반환된다. 예를 들면 (varchar2 (20char) 에서 필드값이 10char만큼 입력되면 나머지 10char에 해당하는 메모리는 자동으로 반환된다.)  

* 숫자  
정수 : number(길이) : 3은 3자리 정수, 5는 5자리 정수 ...  
소수 : number(길이, 길이) : (5,2)는 전체가 5자리에 소수점이 2자리까지.

* 날짜  
date.  
date는 후술할 insert에서 사용하는 포맷이 있는데, 특정 날짜, 시간을 입력하려면 to_date('값', '표시포맷(ex YYYY-MM-DD)')을 사용해야 한다.  

#### 2.1.2 옵션  
* not null  
필드의 값이 null이 되는걸 허락하지 않는다. 기본으로 사용해야한다고 생각하면 좋다.  
* primary key  
not null과 중복 불허 기능을 겸한다.  
해당 테이블을 대표하는 값에 사용하며, 테이블 하나에는 하나의 primary key가 있는 것이 좋다.  
예를들면, 주민번호, 사번, 출석번호 등이 이에 해당한다.  

### 2.2 데이터 생성(Create rud)  
생성한 테이블과 필드에 데이터를 입력하는 과정이다.  
insert into 테이블명 values (파라미터1, 파라미터2, 파라미터3 ...)  

### 2.3 데이터 조회(c Read ud)  
테이블의 데이터를 조회한다. CRUD에서 가장 어렵고 중요하다.  
select 필드명 from 테이블명;

### 2.4 데이터 수정 (cr Update d)  
테이블의 데이터를 수정한다.  
update 테이블명  
set 필드명 = 수정값
where 필드명 = 조건;  

### 2.5 데이터 삭제 (cru Delete)  
테이블의 데이터를 삭제한다.  
delete from 테이블명 where 필드명 = 조건;  

### 2.6 테이블 삭제  
drop table 테이블명; -> 휴지통으로 보낸다.  
drop table 테이블명 cascade constraint purge; -> 완전히 싹 날린다.