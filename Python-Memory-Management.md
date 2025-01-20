## Python의 메모리 관리
- Python Memory Manager가 수행
 
### Memory Allocation
- 메모리 할당의 종류
    - 정적 할당
    - 동적 할당
- 파이썬은 모든 것을 객체로 취급함
    - 동적 할당하고, 참조되지 않으면 회수

### 효율적인 메모리 관리 예시
- 개별적으로 할당하지 말고 리스트, 조인 사용하기
```python
# 비효율적
msg = 'hello'
msg += 'world'

# 효율적
msg = ['hello', 'world']
'\n'.join(msg)
```

- 문자열 + 연산 피하기(문자열은 immutable하여 변경될 때 마다 새로운 메모리 할당해야 함)
```python
# 비효율적
msg2 = 'hello' + msg + 'world'

# 효율적
msg2 = 'hello %s world' % msg
```

- Generator 사용하기(한 번에 하나의 항목에 반환) 이건 좀 추가 공부하자. 데이터 처리할 때 유용할 듯
```python
def __iter__(self):
    return self._generator()
    
def _generator(self):
    for itm in self.items():
        yield itm
```

- 루프 밖에서 평가
- 정확히 무슨 뜻인지는 모르겠는데 정규식 사용할 때 미리 컴파일 해놓으면 패턴 객체 재사용하여 성능 향상
```python
match_regex=re.compile(“foo|bar”)
for i in big_it:
    m = match_regex.search(i)
        ….
```

- 파이썬은 전역 변수보다 로컬 변수에 효율적으로 액세스
    - 함수 자주 쓸 거라면 지역변수에 할당하여 사용
```python
my_local_func = my_obj.func
for i in range(n):
     my_local_function(i)
```

- 내장함수 + 라이브러리 많이 사용하기

- itertools로 루프 제거

- __new__ 덮어쓰기 및 메타 클래스 활용 (이건 아직 잘 모르겠다)
