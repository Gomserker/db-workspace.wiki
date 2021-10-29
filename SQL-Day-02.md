```sql
create table snack(
	snack_num number(30) primary key,
	snack_name varchar2(50 char) not null,
	snack_maker varchar2(50 char) not null,
	snack_weight number(5,1) not null,
	snack_price number(5) not null,
	snack_expire date not null
);

create sequence snack_seq;

insert into snack values (snack_seq.nextval, '양파링', '농심', 60, 1000, sysdate);
insert into snack values (snack_seq.nextval, '새우깡', '농심', 80, 1200, sysdate);
insert into snack values (snack_seq.nextval, '다이제', '오리온', 50, 1600, sysdate);
insert into snack values (snack_seq.nextval, '고래밥', '해태', 80, 1400, sysdate);
insert into snack values (snack_seq.nextval, '하몽', '해태', 120, 1100, sysdate);

select * from snack;
```
**이번 장은 위의 테이블이 있다고 가정하고 진행한다.**

## 1. Oracle DB의 기능 - sequence  
Oracle DB에는 숫자를 자동으로 올리는 기능이 있는데, 이를 sequence라고 한다.  
```sql
create sequence 시퀀스명;  
**[사용 예시]**
create sequence snack_seq;
```  
위와 같이 sequence를 생성하고, 사용할때는 다음과 같다.  
```sql
insert into 테이블명 values (시퀀스명.nextval, 파라미터1, 파라미터2 ...  
**[사용 예시]**
insert into snack values (snack_seq.nextval, '고래밥', '해태', 80, 1400, sysdate);
```  
.nextval은 숫자가 1씩 증가하는 순번을 반환하는 DB 객체이다. sequence에 많은 DB 객체가 있으므로, [여기](https://coding-factory.tistory.com/420) 를 참고할것.  

## 2. 데이터베이스 검색(c Read ud) - select  
데이터베이스를 사용해야한다면 가장 많이 사용하고, 또 잘 사용해야하는 DB의 핵심이라고 할 수 있는, select이다. 정말 중요해서 별도의 수업까지 진행했다.  
```sql
select 필드명 from 테이블명 where 검색 조건 order by 정렬 조건  
**[사용 예시]**
select * from snack where snack_price <= 1500 order by snack expire; 
(SNACK 테이블에서 SNACK_PRICE가 1500 이상인 항목의 모든 정보를 검색하고 SNACK_EXPIRE를 오름차 순으로 정렬한다.) 
```
**이렇게 select를 사용해 나온 결과를 result set이라고 한다. 이는 JDBC를 다루면서 다시 언급될 예정이다.**  
### 2.1 검색에 조건을 더해보자 - where  
위의 과자이름 테이블에서 특정 과자의 정보만을 추출하고 싶을때, 또는 다른 테이블에서 특정 조건을 만족하는 값을 추출하고 싶을때 where를 사용해 조건을 부여할 수 있다.  
사용 방법은 다음과 같다.  
```sql  
select 필드명 from 테이블명 where 검색조건
**[사용 예시]**
select snack_name, snack_price, snack_maker
from snack
where snack_name = '고래밥';
(SNACK 테이블에서 이름이 '고래밥'인 행의 이름, 가격, 제조사를 출력)  
```  

#### 2.1.1 문자열 조건 검색 - %와 like  
* '%깡'  
'깡'으로 끝나는 것  
* '깡%'  
'깡'으로 시작하는 것  
* '%깡%'  
'깡'을 포함하는 것  
**% 검색 조건을 사용할때는 =이 아닌 like를 사용하는 것에 주의한다.**  
```sql  
깡으로 끝나는 과자의 이름과 가격  
select snack_name, snack_price
from snack
where snack_name like '%깡';  
```

#### 2.1.2 열 단위로 계산할때는 통계함수를  
Oracle의 통계함수는 max, min, sum, avg, count 등이 있다.  
```sql
제일 싼 과자는?
select min(snack_price) from snack;  

농심 과자의 평균가격은?
select avg(snack_price)
from snack
where snack_maker = '농심';

유통기한이 지난 과자의 이름과 가격은?
select snack_name, snack_price
from snack
where snack_expire < sysdate; 

가격이 1000원 초과, 1500원 미만인 과자의 모든 정보는?
select *
from snack
where 1000 < snack_price and snack_price < 1500;
(SQL 문에서 and나 or는 문자 그대로 and와 or를 적어주면 된다.)
```  
#### 2.1.3 조건의 조건, 쿼리 속의 쿼리 - Sub Query  
**제일 비싼 과자의 이름과, 제조사, 가격은?**  
위 조건을 달성하는 result set을 출력하려면  
```sql  
select snack_name, snack_maker, snack_price
from snack
where snack_price = max(snack_price);  
```
라고 생각할 수 있지만, SQL에서 통계함수는 where 절에 사용할 수 없다. 때문에 이때 Sub Query를 사용해야 한다.  
사용법은 다음과 같다.  
```sql 
select snack_name, snack_maker, snack_price
from snack
where snack_price = (select max(snack_price) from snack);
```  
이렇게 where 절을 작성하며 괄호안에 select문(query)을 포함시킴으로서 쿼리문 내에서 쿼리문을 사용할 수 있다. 다른 예시는 아래와 같다.  

```sql  
평균가보다 비싼 과자의 이름과 가격은?  
select snack_name, snack_price
from snack
where snack_price > (select avg(snack_price) from snack);  

가장 가벼운 과자의 이름과 가격, 무게는?
select snack_name, snack_price, snack_weight
from snack
where snack_weight = (select min(snack_weight) from snack);  
```
#### 2.1.4 결과를 정렬해야 할때 - order by  
select를 사용해 result set을 출력할때, 기준을 정해 정렬하고 싶을때는 order by 문을 사용한다.  
```sql
select 필드명
from 테이블명
order by 필드명 asc(or desc);

1500원으로 사먹을 수 있는 과자의 모든 정보를, 가격 오름차순으로 정렬
select *
from snack
where snack_price <= 1500
order by snack_price

1500원으로 사먹을 수 있는 과자의 모든 정보를, 가격 내림차순으로 정렬
select *
from snack
where snack_price <= 1500
order by snack_price desc;
```
정렬을 오름차순으로 할 것인지, 내림차순으로 할 것인지를 정할땐 'order by 필드명'에서 필드명 뒤에 asc나 desc를 붙이면 된다.  
asc는 오름차순, desc는 내림차순이지만 디폴트 값은 오름차순, asc이므로 asc는 생략해도 된다.  
