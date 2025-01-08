# SQL 공부하다 알게 된 것들을 정리하는 곳
---
## Question
### cursor.execute() / conn.execute()의 차이 (conn = sqlite3.connect('db'))
> Answer

### LEFT JOIN 예제: FROM Customers인데 어떻게 SELECT에 Orders.OrderID가 올 수 있는가?
> 1. FROM 밑에 LEFT JOIN으로 Orders Table이 결합되었기 때문에 <br>
Customers에 Orders의 컬럼들도 함께 붙어있어 SELECT에서 명시할 수 있다.

> 2. LEFT JOIN을 사용하면, 왼쪽 테이블(이 경우 Customers)의 각 행에 대해 오른쪽 테이블(이 경우 Orders)의 일치하는 행을 결합합니다. <br>
그러므로 Customers 테이블의 컬럼 외에도, **Orders 테이블의 컬럼들이 함께 결과에 포함됩니다.**

### 답을 보면 Århus는 A~ 라인에 포함되어야 하는 것 같다. 
> 유니코드에서는 그게 맞다. 하지만 SQLite가 아스키 기준으로 정렬을 해서 그렇게 보이는 것.<br>
SQLite에서는 정렬 옵션으로 ORDER BY COLLATE ~ 뒤에 BINARY, NOCASE, RTRIM등으로 기준을 변경할 수 있으나 유니코드는 또 없다(!)<br>
정 유니코드로 정렬하고 싶으면 fetchall() 하고 sorted(rows, key=lambda x: locale.strxfrm(x[0]))로 정렬하면 된다.

>```python 
>import locale
>locale.setlocale(locale.LC_COLLATE, 'en_US.UTF-8')
>rows = cursor.execute(    '''
>    SELECT City FROM Customers
>    UNION
>    SELECT City FROM Suppliers
>    ORDER BY City ;
>    ''').fetchall()
>sorted(rows, key=lambda x: locale.strxfrm(x[0]))
>```

### 왜 결과물이 ('Aachen',) 이런식으로 나오는지?
> 1. **튜플 형태**: SQLite의 SELECT 문은 결과를 튜플로 반환합니다. 즉, 하나의 행(row)은 하나의 튜플로 반환되며, 이 튜플은 괄호로 묶여져 있습니다. 예를 들어, 하나의 City 값이 Aachen이라면, 그 값은 튜플 ( 'Aachen', )로 반환됩니다.
> 2. **단일 컬럼 결과**: 쿼리에서 반환되는 컬럼이 단 하나인 경우, 결과는 여전히 튜플 형태로 반환됩니다. SELECT City만 반환되고, City 값은 하나의 요소만 가지는 튜플로 감싸지게 됩니다.

### 쿼리 진행 과정이 복잡해요 #1
```
runSQL(
    '''
    SELECT SupplierName
    FROM Suppliers
    WHERE EXISTS (
        SELECT ProductName 
        FROM Products 
        WHERE Products.SupplierID = Suppliers.SupplierID 
        AND Price < 20);
    '''
)
```
> #### 실행 순서
- Suppliers 테이블에서 각 행(공급업체) 반복
    - 메인 쿼리는 Suppliers 테이블의 모든 공급업체를 하나씩 평가합니다.

- 서브쿼리 실행
    - 각 공급업체에 대해, 서브쿼리가 실행됩니다:<br>
        이 서브쿼리는 현재 공급업체(Suppliers.SupplierID)와 관련된 상품 중에서 **가격이 20 미만인 상품의 이름(ProductName)**을 반환합니다.

- EXISTS 조건 평가
    - 서브쿼리 결과가 비어 있지 않으면(EXISTS가 TRUE), 해당 공급업체의 이름이 반환됩니다.
    - 서브쿼리는 단지 행이 존재하는지 확인만 하므로, 반환되는 값 자체는 중요하지 않습니다.

- 반환 값
    - 서브쿼리: 특정 공급업체의 ProductName 리스트(비어 있거나 최소 하나의 값 포함).
    - 메인 쿼리: EXISTS 조건을 만족하는 공급업체들의 SupplierName.
---
## 기타 안되는 것들 및 대처 방안

### Stored Procedure
> 1. ```cursor.execute("SELECT * FROM Customers WHERE City = ?", (city,)) ``` 처럼 ?를 이용해 변수를 할당한다.
> 2. 뷰 생성
>``` SQL
>    CREATE VIEW CustomersByCity AS
>    SELECT *
>    FROM Customers
>    WHERE City = 'London';
>```

### NULL Funcitons
> NULL Functinos 중 <br>
> IFNULL(), COALESCE() <-- sqlite 사용 가능

### SELECT INTO 문장 
> 데이터를 한 테이블에서 다른 테이블로 복제함, 없으면 새 테이블도 만듦 / 단, SQLite는 제외! <br>
> **INSERT INTO** 테이블1 (컬럼1, 컬럼2, ...)<br>
> **SELECT** ...를 사용해야 한다, 또한 새 테이블 생성은 CREATE TABLE을 사용해야 한다

### ALL / ANY
> ANY는 IN으로 사용해야 한다
> ALL은 ...
> 대체 방법 1. MAX(), MIN() 사용하기 <br>
> MAX() 함수 사용하기 ALL은 서브쿼리의 모든 값과 비교를 요구하므로, 서브쿼리의 최대값을 구해 조건으로 사용
> 대체 방법 2. NOT EXISTS 사용하기 -> 모든 값에 대해 조건을 만족해야 하므로 이를 NOT EXISTS로 표현할 수 있다

---
# 기타 자주 쓸 것 같은 문법

###SQL Wildcard 문자열
> %, _, [], ^, -, {} 앞 두 가지 제외하고 PostgreSQL, MySQL 에서 사용 불가
> [] -> 괄호 안의 문자 중 어떤 것이라도 1개 매칭
> -  -> 범위 내 어떤 문자든 1개 매칭 ex) a-d --> a or b or c or d
> ^  -> [] 내의 문자 포함 금지
> {} -> any excaped character (오라클 디비만 가능))