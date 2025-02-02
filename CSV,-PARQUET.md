# CSV

- Comma Separated Values
- Comma로 value를 구분하고, 줄바꿈 문자로 레코드 구분
- 표준으로 정의된 스키마가 존재하는 것은 아니기 때문에, 꼭 쉼표로 구분할 필요는 없음.

## 장점

- 용량이 매우 매우 작음. json, xml의 2~3배 정도 작음
- 직관적임
- 따로 파서가 필요없어 처리가 간편함

## 단점

- 데이터 오염에 굉장히 취약함
- value 구분하는 문자가 comma 인데 필드에 comma가 존재하는 경우 인식에 문제가 생길 수 있음

## 무결성 검증

- 한 줄의 comma 개수를 카운팅함

# PARQUET

- Hadoop 생태계에서 사용하는 데이터 파일 포맷

![](https://miro.medium.com/v2/resize:fit:1202/format:webp/0*dVVxoDLCN7bTLefL.gif)

- Header, Blocks, Footer…
- Column 기반

![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FORnKW%2FbtrX4YQtWno%2FkZGVfvhG3j8wkYudYHF3P1%2Fimg.png)


## 장점

- 압축률이 높음
    - 같은 컬럼에는 종종 유사한 데이터가 나열된다. 특히 같은 문자열의 반복은 매우 작게 압축할 수 있다. 데이터의 종류에 따라 다르지만, 열 지향 데이터베이스는 압축되지 않은 행 지향 데이터 베이스와 비교하면 1/10 이하로 압축 가능하다.
    - 한 컬럼의 Domain이 작은 경우 반복되는 값이 많을텐데, 이런 걸 압축을 수행할 수 있다는 뜻인 것 같다.
- Disk IO 부담이 적다. (필요한 Column만 로드)

## 단점

- Row 기반 파일 포맷보다 레코드 추가가 느림

## 왜 Big data 관련하여 많이 쓰이는가?
- Big data는 DBMS처럼 지속적으로 레코드를 추가하거나 관리하는 경우보다 아주 큰 데이터를 저장하고 읽는 작업을 반복적으로 수행하므로 일반적인 Row 기반 파일 포맷보다 Column 기반의 파일 포맷으로 압축률을 챙겨주고, 부분적으로 Column을 읽을 때도 유리한 PARQUET를 쓴다.