<style>
.doc-meta { margin: 0 0 6px; }
table { border-collapse: collapse; margin: 6px 0 8px; }
th, td { border: 1px solid rgba(128,128,128,0.7); padding: 3px 8px; text-align: left; vertical-align: top; }
th { background: rgba(59,130,246,0.22); }
.box { margin: 8px 0; padding: 4px 10px; border-radius: 4px; }
.box pre { background: transparent; }
.key  { border: 2px solid #3b82f6; background: rgba(128,128,128,0.16); }
.warn { border: 2px solid #ef4444; background: rgba(128,128,128,0.16); }
.code { border: 2px solid #8b8b8b; background: rgba(128,128,128,0.16); }
.add  { border: 2px dashed #22a55b; background: transparent; }
.ans  { border: 2px dashed #a855f7; background: transparent; }
.req  { border: 2px dashed #f08c00; background: transparent; }
.t-key { color: #3b82f6; } .t-warn { color: #ef4444; } .t-code { color: inherit; }
.t-add { color: #22a55b; } .t-ans { color: #a855f7; } .t-req { color: #f08c00; }
figure { margin: 8px 0; text-align: center; }
figure svg { max-width: 100%; height: auto; }
figcaption { font-size: 0.95em; margin-top: 2px; }
</style>


# Python Object와 Name Binding

<p class="doc-meta"><b>대상</b> Python 입문자 &nbsp;|&nbsp; <b>기준 시점</b> 2026-12-16 (최신 안정판 Python 3.15.3 / 코드 실행 확인: CPython 3.13.18, 3.15.0b4)</p>

**문서 보는 법**

- 회색 배경·실선 상자: **[핵심]**(파랑) 반드시 기억할 규칙, **[주의]**(빨강) 틀리기 쉬운 점·예외, **[코드]**(회색) 직접 실행할 코드.
- 배경 없음·점선 상자: **[보충]**(초록) 이해에 필요한 추가 설명, **[질문 답변]**(보라) 예제가 묻는 질문의 답, **[요청 반영]**(주황) 그림으로 설명하라는 요구의 결과.
- 한두 문장짜리 내용은 상자 없이 문장 앞에 표시만 붙인다.
- 코드에서 `# →` 뒤는 그 줄의 출력이다. `id` 값은 실행할 때마다 달라진다. 그림의 `0x1000` 같은 주소는 설명용 가상 값이다.

**목차** &nbsp; 1. Object, Class, Instance &nbsp;·&nbsp; 2. Object의 요소와 관련된 built-in 함수 &nbsp;·&nbsp; 3. Method와 Attribute의 Referencing &nbsp;·&nbsp; 4. 변수의 실체와 Name &nbsp;·&nbsp; 5. Namespace와 Name Resolution &nbsp;·&nbsp; 6. Namespace 동작 &nbsp;·&nbsp; 7. Assignment와 Name Binding &nbsp;·&nbsp; 8. Name Resolution 동작 확인 &nbsp;·&nbsp; 9. Namespace에서 Name 제거

## 1. Object, Class, Instance

**Object**(객체)는 현실의 현상이나 대상을 프로그램에서 처리할 수 있도록 표현(모델링)한 것이다. Python은 숫자, 문자열, 함수를 포함한 모든 것을 객체로 관리한다. Object는 Class와 Instance로 구분된다.

| 구분 | 정의 | 생성 능력 |
|--------|----------------------------------------------|----------------------------------------------|
| Class | Object를 정의하는 특징을 요약(abstraction)한 템플릿(문서) | 다른 class(child class)를 만들거나 instance를 생성할 수 있다 |
| Instance | Class를 이용해 만든 실체. 예: `10`은 `int` class로 만든 `int` instance | 다른 instance나 class를 생성할 수 없다 |

<div class="box code">

<b class="t-code">[코드] 예제 1 — 출력 결과로 instance 개념 확인</b>

```python
print(int, type(int))   # → <class 'int'> <class 'type'>
x = int(10)             # 10을 int class로 넘겨 int instance를 생성한다
print(x, type(x))       # → 10 <class 'int'>
y = int('20')           # 문자열 '20'으로 int instance를 생성한다
print(y, type(y))       # → 20 <class 'int'>
print(10, type(10))     # → 10 <class 'int'>
```

</div>

- `int`는 Python에 내장된 class이다. `type(대상)`은 대상을 만든 class를 알려 준다(2장).
- 코드에 `10`이라고만 써도 `int(10)`과 같은 int instance가 만들어진다. 매번 `int(10)`이라고 쓰지 않도록 허용한 간단한 표기이다. 따라서 코드의 `10`은 단순한 정수 값이 아니라 int 타입의 instance이다.
- <b class="t-add">[보충]</b> `type(int)`가 `<class 'type'>`인 이유: class도 객체이고, class를 만드는 class가 `type`이기 때문이다.

## 2. Object의 요소와 관련된 built-in 함수

Class는 두 요소로 구성된다. **attribute**는 정적인 데이터(상수, 변수 개념)이고, **method**는 동적인 동작(함수 개념)이다. Class로 생성한 instance도 그 class와 동일한 attribute와 method로 구성된다.

<b class="t-add">[보충]</b> built-in 함수는 별도 준비 없이 바로 호출할 수 있도록 Python에 내장된 함수이다. 아래는 object를 확인하는 built-in 함수와 연산자이다.

| built-in 함수 | 설명 |
|------------------------|----------------------------------------------------------------------------|
| `dir(obj)` | obj가 사용할 수 있는 주요 속성과 메서드 등의 이름 목록을 반환한다 |
| `type(obj)` | obj의 type, 즉 obj를 생성한 class를 반환한다 |
| `id(obj)` | obj의 identity를 반환한다. identity는 obj가 저장된 메모리 주소이다 |
| `isinstance(obj, class)` | `type(obj)`와 class가 일치하면 `True`, 다르면 `False`를 반환한다 |
| `is`, `is not` 연산자 | 두 obj의 id가 같은지 비교해 `True` 또는 `False`를 반환한다 |

<div class="box warn">

<b class="t-warn">[주의]</b> ① `isinstance`는 obj의 type이 class의 child class여도 `True`를 반환한다. 예: `isinstance(True, int)` → `True`. ② `id`가 메모리 주소인 것은 표준 구현인 CPython의 동작이다. 언어 규칙이 보장하는 것은 "객체가 존재하는 동안 유일하고 변하지 않는 정수"라는 점이다.

</div>

<div class="box code">

<b class="t-code">[코드] 예제 2 — object 확인용 built-in 함수의 동작</b>

```python
print(dir(int), dir(3), sep = '\n')  # → ['__abs__', ... 'to_bytes'] 가 두 줄 출력된다
print(id(int), id(3))                # → 140719080373264 140719080832128
print(isinstance(3, int))            # → True
print(isinstance(int, int))          # → False
print(isinstance(int, type))         # → True
a = 3
print(a is 3, a is not 3)            # → True False
```

</div>

- 1행: class `int`와 instance `3`의 `dir` 결과가 같다. instance가 class와 동일한 attribute·method를 갖기 때문이다. `sep = '\n'`은 출력 항목 사이를 줄바꿈으로 구분하라는 뜻이다.
- 4~5행: `int`는 `type` class로 만든 객체이므로(1장) `int`의 instance가 아니고 `type`의 instance이다.
- <b class="t-warn">[주의]</b> Python 3.8부터 7행은 `SyntaxWarning: "is" with 'int' literal. Did you mean "=="?` 경고를 먼저 출력한다. 실행은 계속되어 `True False`가 나온다. 값이 같은지는 `==`로 비교하고, `is`는 같은 객체인지 확인할 때만 쓴다. 7행이 `True`인 이유는 6.1절 [주의]의 ㉮에 있다.

## 3. Method와 Attribute의 Referencing

**Referencing**은 class에 있는 method나 attribute를 참조(사용)하는 행위이다. `대상.이름` 형식으로 쓴다. Class와 instance는 기본적으로 동일한 attribute와 method를 가지므로 둘 다 참조의 대상이 될 수 있다.

| 대상 | 구성 (int class와 `int(3)`이 동일) | method 실행 | attribute 사용 |
|--------------|------------------------------|--------------------------------------|------------------|
| Class `int` | methods: `__abs__`, `__add__`, …<br>attributes: `numerator`, `real`, … | `int.__add__(3, 4)`<br>계산할 instance 3을 첫 인자로 직접 넘긴다 | `int.real` |
| Instance `int(3)` | 위와 같음 | `(3).__add__(4)`<br>instance 3이 메서드에 자동으로 전달된다 | `(3).real` |

- <b class="t-add">[보충]</b> `__add__`는 `+` 연산을 수행하는 메서드이다. `3 + 4`를 실행하면 `int`의 `__add__`가 실행된다.
- <b class="t-add">[보충]</b> `3.__add__(4)`는 `3.`이 실수 표기로 해석되어 SyntaxError가 된다. 숫자에 직접 `.`을 붙일 때는 `(3)`처럼 괄호로 감싼다.
- <b class="t-warn">[주의]</b> `(3).real`은 값 `3`을 돌려준다. `int.real`은 값이 아니라 attribute 정의 `<attribute 'real' of 'int' objects>`를 돌려준다. 값은 instance마다 다르기 때문이다.

<div class="box code">

<b class="t-code">[코드] 예제 3 — class와 instance로 메서드 실행</b>

```python
print(int.__add__(3,4))     # → 7      class로 실행: 3과 4를 모두 넘긴다
x = int(3)
print(x.__add__(4))         # → 7      instance로 실행: x가 자동으로 전달된다
print((3).__add__(4))       # → 7
print(str.upper("Hello"))   # → HELLO  class로 실행
x = str("Hello")
print(x.upper())            # → HELLO  instance로 실행
print("Hello".upper())      # → HELLO
```

</div>

## 4. 변수의 실체와 Name

`a = 2020`은 다음 순서로 처리된다.

1. 우변의 `2020`이 int class에 의해 메모리에 생성된다. 이를 instance 생성(instantiation)이라 한다. 생성된 객체는 type(`int`), value(`2020`), identity(`0x1000`)를 가진다.
2. 좌변의 name `a`를 namespace에 생성하고, 우변의 instance를 `a`에 binding한다.

| 용어 | 정의 |
|--------------|--------------------------------------------------------------------------------------|
| Namespace | name들을 저장하는 공간. 항목마다 'name' 영역과 'reference' 영역으로 나뉜다 |
| Name | 변수명, 함수명, class명, 메서드명, 모듈명 등 다양한 종류의 이름을 통칭하는 말 |
| Name binding | name의 reference 영역에 객체의 id를 저장해 name과 객체를 연결하는 것 |

<figure>
<svg xmlns="http://www.w3.org/2000/svg" width="780" height="118" viewBox="0 0 520 79" role="img" aria-label="a = 2020 실행 후의 namespace와 객체"><defs><marker id="ah" markerWidth="7" markerHeight="6" refX="6.5" refY="3" orient="auto"><path d="M0,0 L7,3 L0,6 z" fill="#3b82f6"/></marker></defs><text x="40" y="12" text-anchor="start" font-family="'Noto Sans CJK KR','Malgun Gothic',sans-serif" font-size="9.5" fill="currentColor" font-weight="bold">Namespace</text><rect x="40" y="16" width="140" height="15" fill="rgba(59,130,246,0.25)" stroke="currentColor" stroke-width="0.8"/><text x="67.5" y="27" text-anchor="middle" font-family="'Noto Sans CJK KR','Malgun Gothic',sans-serif" font-size="9.5" fill="currentColor" font-weight="bold">Name</text><text x="137.5" y="27" text-anchor="middle" font-family="'Noto Sans CJK KR','Malgun Gothic',sans-serif" font-size="9.5" fill="currentColor" font-weight="bold">Reference</text><rect x="40" y="31" width="140" height="15" fill="none" stroke="currentColor" stroke-width="0.8"/><text x="67.5" y="42" text-anchor="middle" font-family="'DejaVu Sans Mono','Noto Sans CJK KR',monospace" font-size="9.5" fill="currentColor">a</text><text x="137.5" y="42" text-anchor="middle" font-family="'DejaVu Sans Mono','Noto Sans CJK KR',monospace" font-size="9.5" fill="currentColor">0x1000</text><rect x="40" y="46" width="140" height="15" fill="none" stroke="currentColor" stroke-width="0.8"/><text x="67.5" y="57" text-anchor="middle" font-family="'DejaVu Sans Mono','Noto Sans CJK KR',monospace" font-size="9.5" fill="currentColor">b</text><text x="137.5" y="57" text-anchor="middle" font-family="'DejaVu Sans Mono','Noto Sans CJK KR',monospace" font-size="9.5" fill="currentColor">0x2000</text><rect x="40" y="61" width="140" height="15" fill="none" stroke="currentColor" stroke-width="0.8"/><text x="67.5" y="72" text-anchor="middle" font-family="'DejaVu Sans Mono','Noto Sans CJK KR',monospace" font-size="9.5" fill="currentColor">x</text><text x="137.5" y="72" text-anchor="middle" font-family="'DejaVu Sans Mono','Noto Sans CJK KR',monospace" font-size="9.5" fill="currentColor">0x3000</text><line x1="95" y1="16" x2="95" y2="76" stroke="currentColor" stroke-width="0.8"/><rect x="300" y="14" width="120" height="40" fill="rgba(240,170,0,0.28)" stroke="currentColor" stroke-width="0.8"/><text x="360.0" y="31.25" text-anchor="middle" font-family="'Noto Sans CJK KR','Malgun Gothic',sans-serif" font-size="9.5" fill="currentColor">type : int</text><text x="360.0" y="43.75" text-anchor="middle" font-family="'Noto Sans CJK KR','Malgun Gothic',sans-serif" font-size="9.5" fill="currentColor">value : 2020</text><text x="428" y="37.5" text-anchor="start" font-family="'Noto Sans CJK KR','Malgun Gothic',sans-serif" font-size="9.5" fill="currentColor">identity : 0x1000</text><line x1="180" y1="38.5" x2="300" y2="38.5" stroke="#3b82f6" stroke-width="1.1" marker-end="url(#ah)"/><text x="240.0" y="34.5" text-anchor="middle" font-family="'Noto Sans CJK KR','Malgun Gothic',sans-serif" font-size="9.5" fill="currentColor">binding</text><text x="360" y="10" text-anchor="middle" font-family="'Noto Sans CJK KR','Malgun Gothic',sans-serif" font-size="9.5" fill="currentColor" font-weight="bold">int instance (객체)</text></svg>
<figcaption>그림 1. <code>a = 2020</code> 실행 후의 상태. Name 열은 생성된 name, Reference 열은 binding된 객체의 identity이다. (b, x의 객체는 생략)</figcaption>
</figure>

<b class="t-key">[핵심]</b> 변수의 실체는 namespace에 등록된 name이다. 값은 name이 아니라 객체에 들어 있다. `print(a)`는 namespace에서 `a`를 찾고, reference에 적힌 `0x1000` 번지(identity)의 객체에서 값 `2020`을 가져온다.

## 5. Namespace와 Name Resolution

### 5.1 Namespace의 종류

| 종류 | 존재 단위 | 관리하는 name |
|--------------------|--------------------|------------------------------------------------------------|
| built-in namespace | 실행 중인 Python에 하나 <b class="t-add">[보충]</b> | built-in 함수, built-in class, built-in class의 메서드 등 |
| global namespace | 모듈(.py 파일)별 | 모듈 전체에 통용되는 name |
| local namespace | 함수, class, 메서드별 | 해당 영역에서만 통용되는 name |

이 문서의 예제는 built-in과 global namespace만 사용한다. local namespace의 세부 동작은 다루지 않는다.

### 5.2 Name binding이 발생하는 경우

Assignment(대입), augmented assignment(7장), class·메서드·함수의 정의, import 등을 실행하면 name binding이 발생한다. Name binding은 객체의 주소를 name에 연결해 적는 행위이고, assignment는 그 행위를 일으키는 대입 문장이다.

### 5.3 Name resolution

**Identifier**는 변수명, 함수명, class명, 메서드명 등의 식별자이다. **Name resolution**은 identifier를 namespace에서 탐색하는 규정이다. 인터프리터(Python 코드를 읽어 실행하는 프로그램)는 코드에서 identifier를 발견하면 아래 규정대로 namespace를 탐색한다.

<b class="t-add">[보충]</b> Scope는 코드가 속한 영역이다. 함수 밖에 쓴 코드의 scope는 global이며, 이때 "현 scope의 namespace"는 global namespace이다.

| 동작 | 해당하는 경우 | 탐색 범위 | name이 있으면 | name이 없으면 |
|------|------------------------------|--------------------------------|---------------|-----------------|
| 읽기 | name이 가리키는 객체를 사용 | 현 scope에서 시작해 상위로 탐색한다.<br>하위 local → 상위 local → global → built-in | 처음 발견한 name을 사용 | `NameError` |
| 쓰기 | name binding, reference 갱신, name 삭제 등 namespace를 변경하는 모든 동작 | 현 scope의 namespace만 검색한다 | 갱신 (`del`은 삭제) | 생성 (`del`은 `NameError`, 9장) |

<b class="t-warn">[주의]</b> 함수 안에서 `global` 또는 `nonlocal` 선언을 한 name은 쓰기 대상이 현 scope가 아닌 선언된 scope의 namespace로 바뀐다.

## 6. Namespace 동작

### 6.1 Name의 등록과 객체 공유

Namespace에 등록되어 있는 name만 사용할 수 있다. 등록된 name은 `del name` 문으로 namespace에서 제거할 수 있다(9장). 그림 2에서 `a`와 `b`의 reference는 같은 주소이고, 값이 다른 `c`는 다른 객체를 가리킨다.

<figure>
<svg xmlns="http://www.w3.org/2000/svg" width="780" height="118" viewBox="0 0 520 79" role="img" aria-label="a, b, c의 name binding"><defs><marker id="ah" markerWidth="7" markerHeight="6" refX="6.5" refY="3" orient="auto"><path d="M0,0 L7,3 L0,6 z" fill="#3b82f6"/></marker></defs><rect x="8" y="24" width="72" height="46" fill="rgba(128,128,128,0.2)" stroke="currentColor" stroke-width="0.8"/><text x="16" y="37" text-anchor="start" font-family="'DejaVu Sans Mono','Noto Sans CJK KR',monospace" font-size="9.5" fill="currentColor">a = 123</text><text x="16" y="50" text-anchor="start" font-family="'DejaVu Sans Mono','Noto Sans CJK KR',monospace" font-size="9.5" fill="currentColor">b = 123</text><text x="16" y="63" text-anchor="start" font-family="'DejaVu Sans Mono','Noto Sans CJK KR',monospace" font-size="9.5" fill="currentColor">c = 100</text><text x="130" y="12" text-anchor="start" font-family="'Noto Sans CJK KR','Malgun Gothic',sans-serif" font-size="9.5" fill="currentColor" font-weight="bold">Namespace</text><rect x="130" y="16" width="120" height="15" fill="rgba(59,130,246,0.25)" stroke="currentColor" stroke-width="0.8"/><text x="152.5" y="27" text-anchor="middle" font-family="'Noto Sans CJK KR','Malgun Gothic',sans-serif" font-size="9.5" fill="currentColor" font-weight="bold">Name</text><text x="212.5" y="27" text-anchor="middle" font-family="'Noto Sans CJK KR','Malgun Gothic',sans-serif" font-size="9.5" fill="currentColor" font-weight="bold">Reference</text><rect x="130" y="31" width="120" height="15" fill="none" stroke="currentColor" stroke-width="0.8"/><text x="152.5" y="42" text-anchor="middle" font-family="'DejaVu Sans Mono','Noto Sans CJK KR',monospace" font-size="9.5" fill="currentColor">a</text><text x="212.5" y="42" text-anchor="middle" font-family="'DejaVu Sans Mono','Noto Sans CJK KR',monospace" font-size="9.5" fill="currentColor">0x1000</text><rect x="130" y="46" width="120" height="15" fill="none" stroke="currentColor" stroke-width="0.8"/><text x="152.5" y="57" text-anchor="middle" font-family="'DejaVu Sans Mono','Noto Sans CJK KR',monospace" font-size="9.5" fill="currentColor">b</text><text x="212.5" y="57" text-anchor="middle" font-family="'DejaVu Sans Mono','Noto Sans CJK KR',monospace" font-size="9.5" fill="currentColor">0x1000</text><rect x="130" y="61" width="120" height="15" fill="none" stroke="currentColor" stroke-width="0.8"/><text x="152.5" y="72" text-anchor="middle" font-family="'DejaVu Sans Mono','Noto Sans CJK KR',monospace" font-size="9.5" fill="currentColor">c</text><text x="212.5" y="72" text-anchor="middle" font-family="'DejaVu Sans Mono','Noto Sans CJK KR',monospace" font-size="9.5" fill="currentColor">0x2000</text><line x1="175" y1="16" x2="175" y2="76" stroke="currentColor" stroke-width="0.8"/><rect x="340" y="16" width="110" height="24" fill="rgba(240,170,0,0.28)" stroke="currentColor" stroke-width="0.8"/><text x="395.0" y="31.5" text-anchor="middle" font-family="'Noto Sans CJK KR','Malgun Gothic',sans-serif" font-size="9.5" fill="currentColor">int instance, value : 123</text><text x="456" y="31.5" text-anchor="start" font-family="'DejaVu Sans Mono','Noto Sans CJK KR',monospace" font-size="9.5" fill="currentColor">0x1000</text><rect x="340" y="52" width="110" height="24" fill="rgba(240,170,0,0.28)" stroke="currentColor" stroke-width="0.8"/><text x="395.0" y="67.5" text-anchor="middle" font-family="'Noto Sans CJK KR','Malgun Gothic',sans-serif" font-size="9.5" fill="currentColor">int instance, value : 100</text><text x="456" y="67.5" text-anchor="start" font-family="'DejaVu Sans Mono','Noto Sans CJK KR',monospace" font-size="9.5" fill="currentColor">0x2000</text><line x1="250" y1="38.5" x2="340" y2="25" stroke="#3b82f6" stroke-width="1.1" marker-end="url(#ah)" stroke-dasharray="3 2"/><line x1="250" y1="53.5" x2="340" y2="31" stroke="#3b82f6" stroke-width="1.1" marker-end="url(#ah)" stroke-dasharray="3 2"/><line x1="250" y1="68.5" x2="340" y2="64" stroke="#3b82f6" stroke-width="1.1" marker-end="url(#ah)" stroke-dasharray="3 2"/><line x1="84" y1="47" x2="126" y2="47" stroke="#3b82f6" stroke-width="1.1" marker-end="url(#ah)"/></svg>
<figcaption>그림 2. 값이 같은 <code>a</code>, <code>b</code>는 하나의 int instance를 함께 가리킨다.</figcaption>
</figure>

<div class="box code">

<b class="t-code">[코드] 예제 5 — name binding 확인</b> (.py 파일로 저장해 실행)

```python
a = 2020
b = 2020
print(id(2020), id(a), id(b))   # → 세 값이 모두 같다
```

</div>

- Assignment로 생성된 name은 변수처럼 사용된다.
- `id(2020)`처럼 값을 직접 넣으면, 그 값으로 생성된 instance의 주소를 반환한다.
- `id(a)`처럼 name을 넣으면, namespace에서 일치하는 name을 찾아 binding된 주소를 반환한다.
- 세 주소가 같은 것은 값이 같은 `2020`을 하나의 객체로 공유해, `a`와 `b`의 reference에 같은 주소가 저장되었기 때문이다.

<div class="box warn">

<b class="t-warn">[주의]</b> 값이 같다고 항상 같은 객체가 되는 것은 아니다. CPython이 객체를 재사용하는 다음 경우에만 주소가 같다.

- ㉮ 작은 정수: 미리 만들어 둔 객체를 재사용한다. 실행 확인 결과 범위는 3.13.18에서 -5~256, 3.15.0b4에서 -5~1024이다.
- ㉯ 한 .py 파일의 함수 밖 코드에 적힌 같은 값: 파일을 실행할 때 하나의 객체로 합쳐진다. 예제 5가 이 경우이다.

대화형 모드(`>>>`)에 예제 5를 한 줄씩 입력하면 줄마다 `2020`이 따로 생성되어 세 주소가 서로 다르다(3.13.18, 3.15.0b4에서 확인). 그러므로 값의 비교에는 `is`가 아니라 `==`를 쓴다.

</div>

### 6.2 Reference의 변경

존재하는 name에 다른 객체가 binding되면 그 name의 reference가 변경된다.

<div class="box code">

<b class="t-code">[코드] 예제 6 — namespace 변화 기록</b>

```python
a = 10             # ①
print(id(a))       # → 140730110541152
a = a + 1          # ②
b = 10             # ③
print(a, b)        # → 11 10
print(id(a))       # → 140730110541184   ①의 id(a)와 다르다
print(id(b))       # → 140730110541152   ①의 id(a)와 같다
print(globals())   # → { ... 'a': 11, 'b': 10}
```

</div>

<figure>
<svg xmlns="http://www.w3.org/2000/svg" width="780" height="208" viewBox="0 0 520 139" role="img" aria-label="예제 6의 namespace 변화"><defs><marker id="ah" markerWidth="7" markerHeight="6" refX="6.5" refY="3" orient="auto"><path d="M0,0 L7,3 L0,6 z" fill="#3b82f6"/></marker></defs><text x="0" y="12" text-anchor="start" font-family="'Noto Sans CJK KR','Malgun Gothic',sans-serif" font-size="9.5" fill="currentColor" font-weight="bold">Built-in namespace</text><rect x="0" y="16" width="100" height="15" fill="rgba(59,130,246,0.25)" stroke="currentColor" stroke-width="0.8"/><text x="25.0" y="27" text-anchor="middle" font-family="'Noto Sans CJK KR','Malgun Gothic',sans-serif" font-size="9.5" fill="currentColor" font-weight="bold">Name</text><text x="75.0" y="27" text-anchor="middle" font-family="'Noto Sans CJK KR','Malgun Gothic',sans-serif" font-size="9.5" fill="currentColor" font-weight="bold">Reference</text><rect x="0" y="31" width="100" height="15" fill="none" stroke="currentColor" stroke-width="0.8"/><text x="25.0" y="42" text-anchor="middle" font-family="'DejaVu Sans Mono','Noto Sans CJK KR',monospace" font-size="9.5" fill="currentColor">int</text><text x="75.0" y="42" text-anchor="middle" font-family="'DejaVu Sans Mono','Noto Sans CJK KR',monospace" font-size="9.5" fill="currentColor">0x500</text><rect x="0" y="46" width="100" height="15" fill="none" stroke="currentColor" stroke-width="0.8"/><text x="25.0" y="57" text-anchor="middle" font-family="'DejaVu Sans Mono','Noto Sans CJK KR',monospace" font-size="9.5" fill="currentColor">print</text><text x="75.0" y="57" text-anchor="middle" font-family="'DejaVu Sans Mono','Noto Sans CJK KR',monospace" font-size="9.5" fill="currentColor">0x550</text><rect x="0" y="61" width="100" height="15" fill="none" stroke="currentColor" stroke-width="0.8"/><text x="25.0" y="72" text-anchor="middle" font-family="'DejaVu Sans Mono','Noto Sans CJK KR',monospace" font-size="9.5" fill="currentColor">id</text><text x="75.0" y="72" text-anchor="middle" font-family="'DejaVu Sans Mono','Noto Sans CJK KR',monospace" font-size="9.5" fill="currentColor">0x600</text><rect x="0" y="76" width="100" height="15" fill="none" stroke="currentColor" stroke-width="0.8"/><text x="25.0" y="87" text-anchor="middle" font-family="'DejaVu Sans Mono','Noto Sans CJK KR',monospace" font-size="9.5" fill="currentColor">globals</text><text x="75.0" y="87" text-anchor="middle" font-family="'DejaVu Sans Mono','Noto Sans CJK KR',monospace" font-size="9.5" fill="currentColor">0x650</text><line x1="50" y1="16" x2="50" y2="91" stroke="currentColor" stroke-width="0.8"/><text x="118" y="12" text-anchor="start" font-family="'Noto Sans CJK KR','Malgun Gothic',sans-serif" font-size="9.5" fill="currentColor" font-weight="bold">① a = 10 실행 후 global</text><rect x="118" y="16" width="130" height="15" fill="none" stroke="currentColor" stroke-width="0.8"/><text x="143.0" y="27" text-anchor="middle" font-family="'DejaVu Sans Mono','Noto Sans CJK KR',monospace" font-size="9.5" fill="currentColor">a</text><text x="208.0" y="27" text-anchor="middle" font-family="'DejaVu Sans Mono','Noto Sans CJK KR',monospace" font-size="9.5" fill="currentColor">0x030</text><line x1="168" y1="16" x2="168" y2="31" stroke="currentColor" stroke-width="0.8"/><text x="118" y="55" text-anchor="start" font-family="'Noto Sans CJK KR','Malgun Gothic',sans-serif" font-size="9.5" fill="currentColor" font-weight="bold">② a = a + 1 실행 후 global</text><rect x="118" y="59" width="130" height="15" fill="none" stroke="currentColor" stroke-width="0.8"/><text x="143.0" y="70" text-anchor="middle" font-family="'DejaVu Sans Mono','Noto Sans CJK KR',monospace" font-size="9.5" fill="currentColor">a</text><text x="208.0" y="70" text-anchor="middle" font-family="'DejaVu Sans Mono','Noto Sans CJK KR',monospace" font-size="9.5" fill="currentColor">0x150</text><line x1="168" y1="59" x2="168" y2="74" stroke="currentColor" stroke-width="0.8"/><text x="118" y="98" text-anchor="start" font-family="'Noto Sans CJK KR','Malgun Gothic',sans-serif" font-size="9.5" fill="currentColor" font-weight="bold">③ b = 10 실행 후 global</text><rect x="118" y="102" width="130" height="15" fill="none" stroke="currentColor" stroke-width="0.8"/><text x="143.0" y="113" text-anchor="middle" font-family="'DejaVu Sans Mono','Noto Sans CJK KR',monospace" font-size="9.5" fill="currentColor">a</text><text x="208.0" y="113" text-anchor="middle" font-family="'DejaVu Sans Mono','Noto Sans CJK KR',monospace" font-size="9.5" fill="currentColor">0x150</text><rect x="118" y="117" width="130" height="15" fill="none" stroke="currentColor" stroke-width="0.8"/><text x="143.0" y="128" text-anchor="middle" font-family="'DejaVu Sans Mono','Noto Sans CJK KR',monospace" font-size="9.5" fill="currentColor">b</text><text x="208.0" y="128" text-anchor="middle" font-family="'DejaVu Sans Mono','Noto Sans CJK KR',monospace" font-size="9.5" fill="currentColor">0x030</text><line x1="168" y1="102" x2="168" y2="132" stroke="currentColor" stroke-width="0.8"/><line x1="183" y1="32" x2="183" y2="43" stroke="#3b82f6" stroke-width="1.1" marker-end="url(#ah)"/><line x1="183" y1="75" x2="183" y2="86" stroke="#3b82f6" stroke-width="1.1" marker-end="url(#ah)"/><text x="254" y="70.0" text-anchor="start" font-family="'Noto Sans CJK KR','Malgun Gothic',sans-serif" font-size="9.5" fill="#ef4444">← 0x030에서 변경</text><text x="348" y="12" text-anchor="start" font-family="'Noto Sans CJK KR','Malgun Gothic',sans-serif" font-size="9.5" fill="currentColor" font-weight="bold">메모리의 객체</text><rect x="348" y="16" width="170" height="15" fill="rgba(59,130,246,0.25)" stroke="currentColor" stroke-width="0.8"/><text x="370.5" y="27" text-anchor="middle" font-family="'Noto Sans CJK KR','Malgun Gothic',sans-serif" font-size="9.5" fill="currentColor" font-weight="bold">주소</text><text x="455.5" y="27" text-anchor="middle" font-family="'Noto Sans CJK KR','Malgun Gothic',sans-serif" font-size="9.5" fill="currentColor" font-weight="bold">객체</text><rect x="348" y="31" width="170" height="15" fill="none" stroke="currentColor" stroke-width="0.8"/><text x="370.5" y="42" text-anchor="middle" font-family="'DejaVu Sans Mono','Noto Sans CJK KR',monospace" font-size="9.5" fill="currentColor">0x500</text><text x="455.5" y="42" text-anchor="middle" font-family="'Noto Sans CJK KR','Malgun Gothic',sans-serif" font-size="9.5" fill="currentColor">&lt;class 'int'&gt; (&#95;&#95;add&#95;&#95; 보유)</text><rect x="348" y="46" width="170" height="15" fill="none" stroke="currentColor" stroke-width="0.8"/><text x="370.5" y="57" text-anchor="middle" font-family="'DejaVu Sans Mono','Noto Sans CJK KR',monospace" font-size="9.5" fill="currentColor">0x550</text><text x="455.5" y="57" text-anchor="middle" font-family="'Noto Sans CJK KR','Malgun Gothic',sans-serif" font-size="9.5" fill="currentColor">&lt;function&gt; print</text><rect x="348" y="61" width="170" height="15" fill="none" stroke="currentColor" stroke-width="0.8"/><text x="370.5" y="72" text-anchor="middle" font-family="'DejaVu Sans Mono','Noto Sans CJK KR',monospace" font-size="9.5" fill="currentColor">0x600</text><text x="455.5" y="72" text-anchor="middle" font-family="'Noto Sans CJK KR','Malgun Gothic',sans-serif" font-size="9.5" fill="currentColor">&lt;function&gt; id</text><rect x="348" y="76" width="170" height="15" fill="none" stroke="currentColor" stroke-width="0.8"/><text x="370.5" y="87" text-anchor="middle" font-family="'DejaVu Sans Mono','Noto Sans CJK KR',monospace" font-size="9.5" fill="currentColor">0x650</text><text x="455.5" y="87" text-anchor="middle" font-family="'Noto Sans CJK KR','Malgun Gothic',sans-serif" font-size="9.5" fill="currentColor">&lt;function&gt; globals</text><rect x="348" y="91" width="170" height="15" fill="none" stroke="currentColor" stroke-width="0.8"/><text x="370.5" y="102" text-anchor="middle" font-family="'DejaVu Sans Mono','Noto Sans CJK KR',monospace" font-size="9.5" fill="currentColor">0x030</text><text x="455.5" y="102" text-anchor="middle" font-family="'Noto Sans CJK KR','Malgun Gothic',sans-serif" font-size="9.5" fill="currentColor">int instance 10</text><rect x="348" y="106" width="170" height="15" fill="none" stroke="currentColor" stroke-width="0.8"/><text x="370.5" y="117" text-anchor="middle" font-family="'DejaVu Sans Mono','Noto Sans CJK KR',monospace" font-size="9.5" fill="currentColor">0x100</text><text x="455.5" y="117" text-anchor="middle" font-family="'Noto Sans CJK KR','Malgun Gothic',sans-serif" font-size="9.5" fill="currentColor">int instance 1</text><rect x="348" y="121" width="170" height="15" fill="none" stroke="currentColor" stroke-width="0.8"/><text x="370.5" y="132" text-anchor="middle" font-family="'DejaVu Sans Mono','Noto Sans CJK KR',monospace" font-size="9.5" fill="currentColor">0x150</text><text x="455.5" y="132" text-anchor="middle" font-family="'Noto Sans CJK KR','Malgun Gothic',sans-serif" font-size="9.5" fill="currentColor">int instance 11</text><line x1="393" y1="16" x2="393" y2="136" stroke="currentColor" stroke-width="0.8"/></svg>
<figcaption>그림 3. 예제 6의 ①~③ 실행 후 global namespace. <code>int</code>, <code>print</code>, <code>id</code>, <code>globals</code>는 built-in namespace에서 찾는다.</figcaption>
</figure>

| 단계 | 처리 과정 |
|----------------|----------------------------------------------------------------------------------------|
| ① `a = 10` | int instance `10`(`0x030`)을 생성한다. global namespace에 `a`가 없으므로 `a`를 생성하고 `0x030`을 저장한다 |
| ② `a = a + 1` | 우변: `a`를 읽어 `10`을 얻고, int instance `1`(`0x100`)과 더한다. 덧셈은 int class의 `__add__`가 수행하며(3장) 결과로 새 int instance `11`(`0x150`)이 생긴다. 좌변: `a`가 이미 있으므로 reference를 `0x150`으로 갱신한다 |
| ③ `b = 10` | 이미 있는 `10`(`0x030`)을 재사용한다(6.1절 [주의] ㉮). `b`를 생성하고 `0x030`을 저장한다 |

- `globals()`는 global namespace의 name과 reference를 dict로 반환하는 built-in 함수이다. <b class="t-add">[보충]</b> 출력에는 주소 대신 그 주소에 있는 객체의 값이 표시된다. `...` 부분은 Python이 자동으로 등록한 `__name__` 등의 name이다.
- <b class="t-key">[핵심]</b> 객체는 변수를 만들 때마다 생성되는 것이 아니라, 값이 사용될 때 생성된다. ②에서 객체 `10`은 바뀌지 않았고 `a`의 reference만 바뀌었다. 그래서 ③의 `b`는 ①과 같은 주소를 갖는다.

## 7. Assignment와 Name Binding

| 분류 | 기호 | 예 | 설명 |
|-----------------|-------------------------------------------|----------|------------------------------|
| assignment | `=` | `a = 10` | `a`에 객체 `10`을 바인딩한다 |
| augmented assignment | `**=`, `+=`, `-=`, `*=`, `//=`, `/=`, `%=`, `<<=`, `>>=`, `&=`, <code>&#124;=</code>, `^=` | `a += 10` | `a`에 `a + 10`의 결과 객체를 바인딩한다 |

<b class="t-add">[보충]</b> Python 3.5부터 행렬 곱 연산용 `@=`도 augmented assignment에 포함된다.

<div class="box code">

<b class="t-code">[코드] 예제 7 — augmented assignment와 id</b> (시작 상태: `a` → 객체 `20`, `b` → 객체 `4`)

```python
a = 20
b = 4
print(id(a), a)   # → 140704795754144 20
a += 1
print(id(a), a)   # → 140704795754176 21
a -= b
print(id(a), a)   # → 140704795754048 17
a *= b + 2
print(id(a), a)   # → 140704795756768 102
```

</div>

<div class="box ans">

<b class="t-ans">[질문 답변] id(a) 결과는 모두 같은가?</b> 모두 다르다. int instance는 만들어진 뒤 값을 바꿀 수 없다. 그래서 augmented assignment는 계산 결과인 새 객체를 만들고 `a`의 reference를 그 주소로 갱신한다. `a *= b + 2`는 우변 `b + 2`(= 6)를 먼저 계산한 뒤 17 × 6 = 102를 바인딩한다.

</div>

<b class="t-warn">[주의]</b> list처럼 내용을 바꿀 수 있는 객체에서는 `+=`가 새 객체를 만들지 않고 기존 객체를 수정하므로 id가 유지된다.

<p><b>식과 문.</b> Assignment는 expression(식)이 아니라 statement(문)이다. 식과 문은 문법적으로 사용할 수 있는 위치가 엄격히 다르다.</p>

| 구분 | 정의 | 예 |
|--------------|----------------------------------------------------------|----------------------------|
| 식(expression) | 한 개의 객체로 evaluate(평가)될 수 있는 것. 한 개의 객체로 평가되므로 name에 바인딩할 수 있다 | `a + 3`, `b + 2`, `id(a)` |
| 문(statement) | 실행할 수 있는(executable) 최소한의 코드 | `a = 20`, `a += 1`, `del a` |

- Assignment는 문이므로 식이 필요한 자리에 쓸 수 없다. `x = (a = 20)`은 SyntaxError이다.
- Python 3.8부터 assignment expression `:=`가 추가되었다. `print((n := 5))`는 `n`에 `5`를 바인딩하고 `5`를 출력한다.
- `a+3`은 식이지만, 이것만 한 줄에 쓰고 Enter를 입력하면 문(수식문)이 된다.

## 8. Name Resolution 동작 확인

<div class="box code">

<b class="t-code">[코드] 예제 8 — built-in 함수와 같은 이름으로 변수를 만들어 사용하면?</b>

```python
x = id(10)          # 1행
print(x)            # 2행 → 10의 주소
id, int = 10, 20    # 3행
print(id, int)      # 4행 → 10 20
print(id(10))       # 5행 → TypeError: 'int' object is not callable
```

</div>

<b class="t-add">[보충]</b> 3행은 좌변의 name에 우변의 값을 순서대로 바인딩한다. `id = 10`, `int = 20`과 결과가 같다.

| 행 | 동작 | name이 발견되는 namespace | 결과 |
|-----|-----------------------|----------------------|--------------------------------------------------|
| 1, 2 | `id`, `print` 읽기 | global에 없음 → built-in | built-in 함수가 실행된다. `x`는 global에 생성된다 |
| 3 | `id`, `int` 쓰기 | global (현 scope) | global에 `id`, `int`가 생성된다. built-in의 `id`, `int`는 그대로 있다 |
| 4 | `print` 읽기 / `id`, `int` 읽기 | built-in / global | `10 20` 출력 |
| 5 | `id` 읽기 | global | `id`가 int instance `10`이므로 `10(10)`을 실행하는 셈이 된다 |

<div class="box ans">

<b class="t-ans">[질문 답변] 오류의 원인.</b> `id`와 `int`는 built-in namespace에 있는 built-in 함수와 class의 이름이다. 3행에서 좌변에 쓰이면서 현재 namespace인 global에 등록되었다. 읽기 탐색은 global을 built-in보다 먼저 검색하므로, 이후의 `id`와 `int`는 global에서 발견된다. `id`는 본래의 함수 기능을 잃고 호출할 수 없는 정수 `10`이 되었다. `sum`, `print` 등 다른 built-in name에서도 같은 일이 일어난다. built-in name과 같은 이름을 변수명으로 쓰면 안 되는 이유이다. 3행 실행 후의 상태는 9장 그림 4의 ②이다.

</div>

<div class="box code">

<b class="t-code">[코드] 예제 9 — keyword는 built-in 함수명과 달리 name으로 사용할 수 없다</b>

```python
import keyword
print(keyword.kwlist)   # → ['False', 'None', 'True', 'and', ... 'yield']
```

</div>

<table>
<tr><th colspan="7">Keywords (35개)</th></tr>
<tr><td><code>False</code></td><td><code>await</code></td><td><code>else</code></td><td><code>import</code></td><td><code>pass</code></td><td><code>and</code></td><td><code>global</code></td></tr>
<tr><td><code>None</code></td><td><code>break</code></td><td><code>except</code></td><td><code>in</code></td><td><code>raise</code></td><td><code>continue</code></td><td><code>is</code></td></tr>
<tr><td><code>True</code></td><td><code>class</code></td><td><code>finally</code></td><td><code>lambda</code></td><td><code>try</code></td><td><code>elif</code></td><td><code>return</code></td></tr>
<tr><td><code>as</code></td><td><code>def</code></td><td><code>from</code></td><td><code>nonlocal</code></td><td><code>while</code></td><td><code>for</code></td><td><code>not</code></td></tr>
<tr><td><code>assert</code></td><td><code>del</code></td><td><code>if</code></td><td><code>or</code></td><td><code>with</code></td><td><code>async</code></td><td><code>yield</code></td></tr>
</table>

- keyword는 문법에 예약된 단어이다. `if = 10`처럼 keyword에 대입하면 실행 전에 `SyntaxError: invalid syntax`가 발생한다. built-in name은 대입이 허용되지만 예제 8의 문제가 생기고, keyword는 대입 자체가 불가능하다.
- <b class="t-warn">[주의]</b> `and`, `continue`, `elif`, `for`, `global`, `is`, `return`도 keyword이며 전체는 35개이다. 3.13.18과 3.15.0b4의 `keyword.kwlist` 실행 결과와 Python 3.15 공식 문서가 일치한다.

## 9. Namespace에서 Name 제거

<div class="box code">

<b class="t-code">[코드] 예제 10 — 등록되지 않은 name 읽기</b>

```python
x = y          # → NameError: name 'y' is not defined
a += 1
print(a, x)
```

</div>

<div class="box ans">

<b class="t-ans">[질문 답변] 결과와 원인.</b> 1행의 우변 `y`를 읽으려고 global과 built-in namespace를 탐색하지만 어디에도 없어 `NameError`가 발생한다. 프로그램은 여기서 멈추므로 2~3행은 실행되지 않는다. 1행을 지우고 실행해도 2행에서 `NameError: name 'a' is not defined`가 발생한다. `a += 1`은 우변 계산에 `a`의 값을 먼저 읽는데 `a`가 namespace에 없기 때문이다.

</div>

<div class="box code">

<b class="t-code">[코드] 예제 11 — del 문의 동작</b>

```python
x = id(10)          # ①
print(x)            # → 10의 주소
id, int = 10, 20    # ②
print(id, int)      # → 10 20
del id              # ③
del int             # ③
print(id(10))       # → 10의 주소 (2행의 출력과 같다)
del x               # ④
print(x)            # → NameError: name 'x' is not defined
del float           # → NameError: name 'float' is not defined (윗줄을 지워야 실행된다)
```

</div>

<b class="t-key">[핵심]</b> `del name`은 쓰기 동작이다. 현재 참조하는 namespace(현 scope)에서만 해당 name을 찾아 삭제한다(5.3절). 따라서 global scope의 코드로는 built-in namespace의 name을 수정하거나 삭제할 수 없다.

<div class="box req">

<b class="t-req">[요청 반영] Built-in namespace와 global namespace의 단계별 상태</b>

<figure>
<svg xmlns="http://www.w3.org/2000/svg" width="780" height="141" viewBox="0 0 520 94" role="img" aria-label="예제 11의 단계별 namespace"><defs><marker id="ah" markerWidth="7" markerHeight="6" refX="6.5" refY="3" orient="auto"><path d="M0,0 L7,3 L0,6 z" fill="#3b82f6"/></marker></defs><text x="0" y="12" text-anchor="start" font-family="'Noto Sans CJK KR','Malgun Gothic',sans-serif" font-size="9.5" fill="currentColor" font-weight="bold">Built-in namespace</text><rect x="0" y="16" width="115" height="15" fill="rgba(59,130,246,0.25)" stroke="currentColor" stroke-width="0.8"/><text x="20.0" y="27" text-anchor="middle" font-family="'Noto Sans CJK KR','Malgun Gothic',sans-serif" font-size="9.5" fill="currentColor" font-weight="bold">Name</text><text x="77.5" y="27" text-anchor="middle" font-family="'Noto Sans CJK KR','Malgun Gothic',sans-serif" font-size="9.5" fill="currentColor" font-weight="bold">가리키는 객체</text><rect x="0" y="31" width="115" height="15" fill="none" stroke="currentColor" stroke-width="0.8"/><text x="20.0" y="42" text-anchor="middle" font-family="'DejaVu Sans Mono','Noto Sans CJK KR',monospace" font-size="9.5" fill="currentColor">id</text><text x="77.5" y="42" text-anchor="middle" font-family="'Noto Sans CJK KR','Malgun Gothic',sans-serif" font-size="9.5" fill="currentColor">id 함수</text><rect x="0" y="46" width="115" height="15" fill="none" stroke="currentColor" stroke-width="0.8"/><text x="20.0" y="57" text-anchor="middle" font-family="'DejaVu Sans Mono','Noto Sans CJK KR',monospace" font-size="9.5" fill="currentColor">print</text><text x="77.5" y="57" text-anchor="middle" font-family="'Noto Sans CJK KR','Malgun Gothic',sans-serif" font-size="9.5" fill="currentColor">print 함수</text><rect x="0" y="61" width="115" height="15" fill="none" stroke="currentColor" stroke-width="0.8"/><text x="20.0" y="72" text-anchor="middle" font-family="'DejaVu Sans Mono','Noto Sans CJK KR',monospace" font-size="9.5" fill="currentColor">int</text><text x="77.5" y="72" text-anchor="middle" font-family="'Noto Sans CJK KR','Malgun Gothic',sans-serif" font-size="9.5" fill="currentColor">class int</text><rect x="0" y="76" width="115" height="15" fill="none" stroke="currentColor" stroke-width="0.8"/><text x="20.0" y="87" text-anchor="middle" font-family="'DejaVu Sans Mono','Noto Sans CJK KR',monospace" font-size="9.5" fill="currentColor">float</text><text x="77.5" y="87" text-anchor="middle" font-family="'Noto Sans CJK KR','Malgun Gothic',sans-serif" font-size="9.5" fill="currentColor">class float</text><line x1="40" y1="16" x2="40" y2="91" stroke="currentColor" stroke-width="0.8"/><text x="124" y="12" text-anchor="start" font-family="'Noto Sans CJK KR','Malgun Gothic',sans-serif" font-size="9.5" fill="currentColor" font-weight="bold">① global</text><rect x="124" y="16" width="86" height="15" fill="none" stroke="currentColor" stroke-width="0.8"/><text x="136.5" y="27" text-anchor="middle" font-family="'DejaVu Sans Mono','Noto Sans CJK KR',monospace" font-size="9.5" fill="currentColor">x</text><text x="179.5" y="27" text-anchor="middle" font-family="'Noto Sans CJK KR','Malgun Gothic',sans-serif" font-size="9.5" fill="currentColor">id(10) 결과</text><line x1="149" y1="16" x2="149" y2="31" stroke="currentColor" stroke-width="0.8"/><text x="167" y="88" text-anchor="middle" font-family="'Noto Sans CJK KR','Malgun Gothic',sans-serif" font-size="9.5" fill="#3b82f6">id → built-in</text><line x1="211" y1="24" x2="222" y2="24" stroke="#3b82f6" stroke-width="1.1" marker-end="url(#ah)"/><text x="223" y="12" text-anchor="start" font-family="'Noto Sans CJK KR','Malgun Gothic',sans-serif" font-size="9.5" fill="currentColor" font-weight="bold">② global</text><rect x="223" y="16" width="86" height="15" fill="none" stroke="currentColor" stroke-width="0.8"/><text x="235.5" y="27" text-anchor="middle" font-family="'DejaVu Sans Mono','Noto Sans CJK KR',monospace" font-size="9.5" fill="currentColor">x</text><text x="278.5" y="27" text-anchor="middle" font-family="'Noto Sans CJK KR','Malgun Gothic',sans-serif" font-size="9.5" fill="currentColor">id(10) 결과</text><rect x="223" y="31" width="86" height="15" fill="none" stroke="currentColor" stroke-width="0.8"/><text x="235.5" y="42" text-anchor="middle" font-family="'DejaVu Sans Mono','Noto Sans CJK KR',monospace" font-size="9.5" fill="currentColor">id</text><text x="278.5" y="42" text-anchor="middle" font-family="'Noto Sans CJK KR','Malgun Gothic',sans-serif" font-size="9.5" fill="currentColor">10</text><rect x="223" y="46" width="86" height="15" fill="none" stroke="currentColor" stroke-width="0.8"/><text x="235.5" y="57" text-anchor="middle" font-family="'DejaVu Sans Mono','Noto Sans CJK KR',monospace" font-size="9.5" fill="currentColor">int</text><text x="278.5" y="57" text-anchor="middle" font-family="'Noto Sans CJK KR','Malgun Gothic',sans-serif" font-size="9.5" fill="currentColor">20</text><line x1="248" y1="16" x2="248" y2="61" stroke="currentColor" stroke-width="0.8"/><text x="266" y="88" text-anchor="middle" font-family="'Noto Sans CJK KR','Malgun Gothic',sans-serif" font-size="9.5" fill="#ef4444">id → global</text><line x1="310" y1="24" x2="321" y2="24" stroke="#3b82f6" stroke-width="1.1" marker-end="url(#ah)"/><text x="322" y="12" text-anchor="start" font-family="'Noto Sans CJK KR','Malgun Gothic',sans-serif" font-size="9.5" fill="currentColor" font-weight="bold">③ global</text><rect x="322" y="16" width="86" height="15" fill="none" stroke="currentColor" stroke-width="0.8"/><text x="334.5" y="27" text-anchor="middle" font-family="'DejaVu Sans Mono','Noto Sans CJK KR',monospace" font-size="9.5" fill="currentColor">x</text><text x="377.5" y="27" text-anchor="middle" font-family="'Noto Sans CJK KR','Malgun Gothic',sans-serif" font-size="9.5" fill="currentColor">id(10) 결과</text><line x1="347" y1="16" x2="347" y2="31" stroke="currentColor" stroke-width="0.8"/><text x="365" y="88" text-anchor="middle" font-family="'Noto Sans CJK KR','Malgun Gothic',sans-serif" font-size="9.5" fill="#3b82f6">id → built-in</text><line x1="409" y1="24" x2="420" y2="24" stroke="#3b82f6" stroke-width="1.1" marker-end="url(#ah)"/><text x="421" y="12" text-anchor="start" font-family="'Noto Sans CJK KR','Malgun Gothic',sans-serif" font-size="9.5" fill="currentColor" font-weight="bold">④ global</text><rect x="421" y="16" width="86" height="15" fill="none" stroke="currentColor" stroke-width="0.8"/><text x="464.0" y="27" text-anchor="middle" font-family="'Noto Sans CJK KR','Malgun Gothic',sans-serif" font-size="9.5" fill="currentColor">(name 없음)</text><text x="464" y="88" text-anchor="middle" font-family="'Noto Sans CJK KR','Malgun Gothic',sans-serif" font-size="9.5" fill="#3b82f6">id → built-in</text></svg>
<figcaption>그림 4. 예제 11의 ①~④ 실행 후 global namespace와 <code>id</code> 읽기 탐색 결과. Built-in namespace는 변하지 않는다.</figcaption>
</figure>

- ①: `id`가 global에 없어 built-in의 id 함수가 실행된다. 결과 정수가 `x`에 바인딩된다.
- ②: 쓰기는 현 scope에만 적용되므로 `id`, `int`가 global에 생성된다. 이때부터 `id`는 global의 `10`으로 읽힌다(예제 8).
- ③: `del id`, `del int`는 global의 name만 삭제한다. `id` 탐색이 다시 built-in까지 올라가므로 `id(10)`이 정상 실행된다.
- ④: `del x` 이후 `x`는 global과 built-in 어디에도 없으므로 `print(x)`는 `NameError`이다.
- `del float`: `float`은 built-in namespace에만 있다. `del`은 global namespace만 검색하므로 삭제할 name을 찾지 못해 `NameError`가 된다.

</div>
