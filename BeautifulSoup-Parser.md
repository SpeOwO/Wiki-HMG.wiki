1. Beautifulsoup 객체 parser 차이는 뭐지?
parser에는 html, html5lib, xml, lxml 등이 있다
- html.parser
    - 파이썬 내장 html 파서
    - BeautifulSoup(\<a>\<b/>\</a>, "html.parser")
        - \<a>\<b>\</b>\</a>
    -  독립형 태그 \<b/>는 html에서 유효하지 않기 때문에 <b></b>로 파싱됨

- xml
    - 파이썬 내장 xml 모듈 사용
    - print(BeautifulSoup("\<a>\<b/>\</a>", "xml"))
        - \<?xml version="1.0" encoding="utf-8"?>
        - \<a>\<b/>\</a>
    - xml 선언이 붙고, 독립형 태그 보존

- lxml
    - 파이썬 외부 lxml 라이브러리, 따라서 패키지 인스톨 해주어야 함
    - BeautifulSoup("\<a>\</p>", "lxml")
    - \<html>\<body>\<a>\</a>\</body>\</html>
    - html 태그 + body 태그 생기고 독립형 태그 인식, p 태그는 열리지 않고 닫히기만 하여 인식 안 됨

- html5lib
    - html5 표준을 따르는 파서
    - BeautifulSoup("\<a>\</p>", "html5lib")
        - \<html>\<head>\</head>\<body>\<a>\<p>\</p>\</a>\</body>\</html>
    - 잘못된 태그도 최대한 여유롭게 용인
    - 상대적으로 느리게 동작하지만 강력한 파싱 능력
    - 잘못된 html 파일이 많은 경우 써봄직하다. 