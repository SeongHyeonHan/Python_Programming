# Python Object와 Name Binding

**대상** Python 입문자 &nbsp;|&nbsp; **기준 시점** 2026-12-16 (최신 안정판 Python 3.15.3 / 코드 실행 확인: CPython 3.13.18, 3.15.0b4)

**문서 보는 법**

| 표시 | 의미 |
|---|---|
| **IMPORTANT** 상자 · 📌 **핵심** | 반드시 기억할 규칙 |
| **WARNING** 상자 · ⚠️ **주의** | 틀리기 쉬운 점, 예외, 바로잡은 내용 |
| **NOTE** 상자 · 💡 **보충** | 이해와 실습에 필요한 추가 설명 |
| **TIP** 상자 · ✅ **답변** | 예제가 묻는 질문의 답 |
| 📝 **요청 반영** | 그림으로 설명하라는 요구의 결과 |
| `#### 예제` + 코드 블록 | 직접 실행할 코드. `# →` 뒤는 그 줄의 출력이다 |

**목차**

1. [Object, Class, Instance](#1-object-class-instance)
2. [Object의 요소와 관련된 built-in 함수](#2-object의-요소와-관련된-built-in-함수)
3. [Method와 Attribute의 Referencing](#3-method와-attribute의-referencing)
4. [변수의 실체와 Name](#4-변수의-실체와-name)
5. [Namespace와 Name Resolution](#5-namespace와-name-resolution)
6. [Namespace 동작](#6-namespace-동작)
7. [Assignment와 Name Binding](#7-assignment와-name-binding)
8. [Name Resolution 동작 확인](#8-name-resolution-동작-확인)
9. [Namespace에서 Name 제거](#9-namespace에서-name-제거)

## 1. Object, Class, Instance

**Object**(객체)는 현실의 현상이나 대상을 프로그램에서 처리할 수 있도록 표현(모델링)한 것이다. Python은 숫자, 문자열, 함수를 포함한 모든 것을 객체로 관리한다. Object는 Class와 Instance로 구분된다.

| 구분 | 정의 | 생성 능력 |
|--------|----------------------------------------------|----------------------------------------------|
| Class | Object를 정의하는 특징을 요약(abstraction)한 템플릿(문서) | 다른 class(child class)를 만들거나 instance를 생성할 수 있다 |
| Instance | Class를 이용해 만든 실체. 예: `10`은 `int` class로 만든 `int` instance | 다른 instance나 class를 생성할 수 없다 |

#### 예제 1 — 출력 결과로 instance 개념 확인

```python
print(int, type(int))   # → <class 'int'> <class 'type'>
x = int(10)             # 10을 int class로 넘겨 int instance를 생성한다
print(x, type(x))       # → 10 <class 'int'>
y = int('20')           # 문자열 '20'으로 int instance를 생성한다
print(y, type(y))       # → 20 <class 'int'>
print(10, type(10))     # → 10 <class 'int'>
```

- `int`는 Python에 내장된 class이다. `type(대상)`은 대상을 만든 class를 알려 준다(2장).
- 코드에 `10`이라고만 써도 `int(10)`과 같은 int instance가 만들어진다. 매번 `int(10)`이라고 쓰지 않도록 허용한 간단한 표기이다. 따라서 코드의 `10`은 단순한 정수 값이 아니라 int 타입의 instance이다.
- 💡 **보충** `type(int)`가 `<class 'type'>`인 이유: class도 객체이고, class를 만드는 class가 `type`이기 때문이다.

## 2. Object의 요소와 관련된 built-in 함수

Class는 두 요소로 구성된다. **attribute**는 정적인 데이터(상수, 변수 개념)이고, **method**는 동적인 동작(함수 개념)이다. Class로 생성한 instance도 그 class와 동일한 attribute와 method로 구성된다.

💡 **보충** built-in 함수는 별도 준비 없이 바로 호출할 수 있도록 Python에 내장된 함수이다. 아래는 object를 확인하는 built-in 함수와 연산자이다.

| built-in 함수 | 설명 |
|------------------------|----------------------------------------------------------------------------|
| `dir(obj)` | obj가 사용할 수 있는 주요 속성과 메서드 등의 이름 목록을 반환한다 |
| `type(obj)` | obj의 type, 즉 obj를 생성한 class를 반환한다 |
| `id(obj)` | obj의 identity를 반환한다. identity는 obj가 저장된 메모리 주소이다 |
| `isinstance(obj, class)` | `type(obj)`와 class가 일치하면 `True`, 다르면 `False`를 반환한다 |
| `is`, `is not` 연산자 | 두 obj의 id가 같은지 비교해 `True` 또는 `False`를 반환한다 |

> [!WARNING]
> **주의** ① `isinstance`는 obj의 type이 class의 child class여도 `True`를 반환한다. 예: `isinstance(True, int)` → `True`. ② `id`가 메모리 주소인 것은 표준 구현인 CPython의 동작이다. 언어 규칙이 보장하는 것은 "객체가 존재하는 동안 유일하고 변하지 않는 정수"라는 점이다.

#### 예제 2 — object 확인용 built-in 함수의 동작

```python
print(dir(int), dir(3), sep = '\n')  # → ['__abs__', ... 'to_bytes'] 가 두 줄 출력된다
print(id(int), id(3))                # → 140719080373264 140719080832128
print(isinstance(3, int))            # → True
print(isinstance(int, int))          # → False
print(isinstance(int, type))         # → True
a = 3
print(a is 3, a is not 3)            # → True False
```

- 1행: class `int`와 instance `3`의 `dir` 결과가 같다. instance가 class와 동일한 attribute·method를 갖기 때문이다. `sep = '\n'`은 출력 항목 사이를 줄바꿈으로 구분하라는 뜻이다.
- 4\~5행: `int`는 `type` class로 만든 객체이므로(1장) `int`의 instance가 아니고 `type`의 instance이다.
- ⚠️ **주의** Python 3.8부터 7행은 `SyntaxWarning: "is" with 'int' literal. Did you mean "=="?` 경고를 먼저 출력한다. 실행은 계속되어 `True False`가 나온다. 값이 같은지는 `==`로 비교하고, `is`는 같은 객체인지 확인할 때만 쓴다. 7행이 `True`인 이유는 6.1절 ⚠️ 주의의 ㉮에 있다.

## 3. Method와 Attribute의 Referencing

**Referencing**은 class에 있는 method나 attribute를 참조(사용)하는 행위이다. `대상.이름` 형식으로 쓴다. Class와 instance는 기본적으로 동일한 attribute와 method를 가지므로 둘 다 참조의 대상이 될 수 있다.

| 대상 | 구성 (int class와 `int(3)`이 동일) | method 실행 | attribute 사용 |
|--------------|------------------------------|--------------------------------------|------------------|
| Class `int` | methods: `__abs__`, `__add__`, …<br>attributes: `numerator`, `real`, … | `int.__add__(3, 4)`<br>계산할 instance 3을 첫 인자로 직접 넘긴다 | `int.real` |
| Instance `int(3)` | 위와 같음 | `(3).__add__(4)`<br>instance 3이 메서드에 자동으로 전달된다 | `(3).real` |

- 💡 **보충** `__add__`는 `+` 연산을 수행하는 메서드이다. `3 + 4`를 실행하면 `int`의 `__add__`가 실행된다.
- 💡 **보충** `3.__add__(4)`는 `3.`이 실수 표기로 해석되어 SyntaxError가 된다. 숫자에 직접 `.`을 붙일 때는 `(3)`처럼 괄호로 감싼다.
- ⚠️ **주의** `(3).real`은 값 `3`을 돌려준다. `int.real`은 값이 아니라 attribute 정의 `<attribute 'real' of 'int' objects>`를 돌려준다. 값은 instance마다 다르기 때문이다.

#### 예제 3 — class와 instance로 메서드 실행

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

## 4. 변수의 실체와 Name

`a = 2020`은 다음 순서로 처리된다.

1. 우변의 `2020`이 int class에 의해 메모리에 생성된다. 이를 instance 생성(instantiation)이라 한다. 생성된 객체는 type(`int`), value(`2020`), identity(`0x1000`)를 가진다.
2. 좌변의 name `a`를 namespace에 생성하고, 우변의 instance를 `a`에 binding한다.

| 용어 | 정의 |
|--------------|--------------------------------------------------------------------------------------|
| Namespace | name들을 저장하는 공간. 항목마다 'name' 영역과 'reference' 영역으로 나뉜다 |
| Name | 변수명, 함수명, class명, 메서드명, 모듈명 등 다양한 종류의 이름을 통칭하는 말 |
| Name binding | name의 reference 영역에 객체의 id를 저장해 name과 객체를 연결하는 것 |

```mermaid
flowchart LR
    NS["<b>Namespace</b><br>Name │ Reference<br>─────────<br>a │ 0x1000<br>b │ 0x2000<br>x │ 0x3000"]
    OBJ["<b>int instance (객체)</b><br>type : int<br>value : 2020<br>identity : 0x1000"]
    NS -- "a binding" --> OBJ
    classDef obj fill:#fef3c7,stroke:#b45309,color:#111
    class OBJ obj
```

*그림 1. `a = 2020` 실행 후의 상태. Name 열은 생성된 name, Reference 열은 binding된 객체의 identity이다. (b, x의 객체는 생략)*

📌 **핵심** 변수의 실체는 namespace에 등록된 name이다. 값은 name이 아니라 객체에 들어 있다. `print(a)`는 namespace에서 `a`를 찾고, reference에 적힌 `0x1000` 번지(identity)의 객체에서 값 `2020`을 가져온다.

## 5. Namespace와 Name Resolution

### 5.1 Namespace의 종류

| 종류 | 존재 단위 | 관리하는 name |
|--------------------|--------------------|------------------------------------------------------------|
| built-in namespace | 실행 중인 Python에 하나 💡 **보충** | built-in 함수, built-in class, built-in class의 메서드 등 |
| global namespace | 모듈(.py 파일)별 | 모듈 전체에 통용되는 name |
| local namespace | 함수, class, 메서드별 | 해당 영역에서만 통용되는 name |

이 문서의 예제는 built-in과 global namespace만 사용한다. local namespace의 세부 동작은 다루지 않는다.

### 5.2 Name binding이 발생하는 경우

Assignment(대입), augmented assignment(7장), class·메서드·함수의 정의, import 등을 실행하면 name binding이 발생한다. Name binding은 객체의 주소를 name에 연결해 적는 행위이고, assignment는 그 행위를 일으키는 대입 문장이다.

### 5.3 Name resolution

**Identifier**는 변수명, 함수명, class명, 메서드명 등의 식별자이다. **Name resolution**은 identifier를 namespace에서 탐색하는 규정이다. 인터프리터(Python 코드를 읽어 실행하는 프로그램)는 코드에서 identifier를 발견하면 아래 규정대로 namespace를 탐색한다.

💡 **보충** Scope는 코드가 속한 영역이다. 함수 밖에 쓴 코드의 scope는 global이며, 이때 "현 scope의 namespace"는 global namespace이다.

| 동작 | 해당하는 경우 | 탐색 범위 | name이 있으면 | name이 없으면 |
|------|------------------------------|--------------------------------|---------------|-----------------|
| 읽기 | name이 가리키는 객체를 사용 | 현 scope에서 시작해 상위로 탐색한다.<br>하위 local → 상위 local → global → built-in | 처음 발견한 name을 사용 | `NameError` |
| 쓰기 | name binding, reference 갱신, name 삭제 등 namespace를 변경하는 모든 동작 | 현 scope의 namespace만 검색한다 | 갱신 (`del`은 삭제) | 생성 (`del`은 `NameError`, 9장) |

⚠️ **주의** 함수 안에서 `global` 또는 `nonlocal` 선언을 한 name은 쓰기 대상이 현 scope가 아닌 선언된 scope의 namespace로 바뀐다.

## 6. Namespace 동작

### 6.1 Name의 등록과 객체 공유

Namespace에 등록되어 있는 name만 사용할 수 있다. 등록된 name은 `del name` 문으로 namespace에서 제거할 수 있다(9장). 그림 2에서 `a`와 `b`의 reference는 같은 주소이고, 값이 다른 `c`는 다른 객체를 가리킨다.

```mermaid
flowchart LR
    CODE["a = 123<br>b = 123<br>c = 100"] --> NS
    subgraph NS["Namespace (Name │ Reference)"]
        A["a │ 0x1000"]
        B["b │ 0x1000"]
        C["c │ 0x2000"]
    end
    O1["int instance, value : 123<br>0x1000"]
    O2["int instance, value : 100<br>0x2000"]
    A -.-> O1
    B -.-> O1
    C -.-> O2
    classDef obj fill:#fef3c7,stroke:#b45309,color:#111
    class O1,O2 obj
```

*그림 2. 값이 같은 `a`, `b`는 하나의 int instance를 함께 가리킨다.*

#### 예제 5 — name binding 확인

(.py 파일로 저장해 실행)

```python
a = 2020
b = 2020
print(id(2020), id(a), id(b))   # → 세 값이 모두 같다
```

- Assignment로 생성된 name은 변수처럼 사용된다.
- `id(2020)`처럼 값을 직접 넣으면, 그 값으로 생성된 instance의 주소를 반환한다.
- `id(a)`처럼 name을 넣으면, namespace에서 일치하는 name을 찾아 binding된 주소를 반환한다.
- 세 주소가 같은 것은 값이 같은 `2020`을 하나의 객체로 공유해, `a`와 `b`의 reference에 같은 주소가 저장되었기 때문이다.

> [!WARNING]
> **주의** 값이 같다고 항상 같은 객체가 되는 것은 아니다. CPython이 객체를 재사용하는 다음 경우에만 주소가 같다.
>
> - ㉮ 작은 정수: 미리 만들어 둔 객체를 재사용한다. 실행 확인 결과 범위는 3.13.18에서 -5\~256, 3.15.0b4에서 -5\~1024이다.
> - ㉯ 한 .py 파일의 함수 밖 코드에 적힌 같은 값: 파일을 실행할 때 하나의 객체로 합쳐진다. 예제 5가 이 경우이다.
>
> 대화형 모드(`>>>`)에 예제 5를 한 줄씩 입력하면 줄마다 `2020`이 따로 생성되어 세 주소가 서로 다르다(3.13.18, 3.15.0b4에서 확인). 그러므로 값의 비교에는 `is`가 아니라 `==`를 쓴다.

### 6.2 Reference의 변경

존재하는 name에 다른 객체가 binding되면 그 name의 reference가 변경된다.

#### 예제 6 — namespace 변화 기록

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

```mermaid
flowchart LR
    S1["<b>① a = 10 실행 후</b><br>global namespace<br>─────────<br>a → 0x030"]
    S2["<b>② a = a + 1 실행 후</b><br>global namespace<br>─────────<br>a → 0x150<br>(0x030에서 변경)"]
    S3["<b>③ b = 10 실행 후</b><br>global namespace<br>─────────<br>a → 0x150<br>b → 0x030 (재사용)"]
    MEM["<b>메모리의 객체</b><br>─────────<br>0x030 : int 10<br>0x100 : int 1<br>0x150 : int 11"]
    S1 ==> S2 ==> S3 -.- MEM
    classDef obj fill:#fef3c7,stroke:#b45309,color:#111
    classDef chg fill:#fee2e2,stroke:#b91c1c,color:#111
    class MEM obj
    class S2 chg
```

*그림 3. 예제 6의 ①\~③ 실행 후 global namespace. `int`, `print`, `id`, `globals`는 built-in namespace에서 찾는다.*

| 단계 | 처리 과정 |
|----------------|----------------------------------------------------------------------------------------|
| ① `a = 10` | int instance `10`(`0x030`)을 생성한다. global namespace에 `a`가 없으므로 `a`를 생성하고 `0x030`을 저장한다 |
| ② `a = a + 1` | 우변: `a`를 읽어 `10`을 얻고, int instance `1`(`0x100`)과 더한다. 덧셈은 int class의 `__add__`가 수행하며(3장) 결과로 새 int instance `11`(`0x150`)이 생긴다. 좌변: `a`가 이미 있으므로 reference를 `0x150`으로 갱신한다 |
| ③ `b = 10` | 이미 있는 `10`(`0x030`)을 재사용한다(6.1절 ⚠️ 주의 ㉮). `b`를 생성하고 `0x030`을 저장한다 |

- `globals()`는 global namespace의 name과 reference를 dict로 반환하는 built-in 함수이다. 💡 **보충** 출력에는 주소 대신 그 주소에 있는 객체의 값이 표시된다. `...` 부분은 Python이 자동으로 등록한 `__name__` 등의 name이다.
- 📌 **핵심** 객체는 변수를 만들 때마다 생성되는 것이 아니라, 값이 사용될 때 생성된다. ②에서 객체 `10`은 바뀌지 않았고 `a`의 reference만 바뀌었다. 그래서 ③의 `b`는 ①과 같은 주소를 갖는다.

## 7. Assignment와 Name Binding

| 분류 | 기호 | 예 | 설명 |
|-----------------|-------------------------------------------|----------|------------------------------|
| assignment | `=` | `a = 10` | `a`에 객체 `10`을 바인딩한다 |
| augmented assignment | `**=`, `+=`, `-=`, `*=`, `//=`, `/=`, `%=`, `<<=`, `>>=`, `&=`, <code>&#124;=</code>, `^=` | `a += 10` | `a`에 `a + 10`의 결과 객체를 바인딩한다 |

💡 **보충** Python 3.5부터 행렬 곱 연산용 `@=`도 augmented assignment에 포함된다.

#### 예제 7 — augmented assignment와 id

(시작 상태: `a` → 객체 `20`, `b` → 객체 `4`)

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

> [!TIP]
> **답변 — id(a) 결과는 모두 같은가?** 모두 다르다. int instance는 만들어진 뒤 값을 바꿀 수 없다. 그래서 augmented assignment는 계산 결과인 새 객체를 만들고 `a`의 reference를 그 주소로 갱신한다. `a *= b + 2`는 우변 `b + 2`(= 6)를 먼저 계산한 뒤 17 × 6 = 102를 바인딩한다.

⚠️ **주의** list처럼 내용을 바꿀 수 있는 객체에서는 `+=`가 새 객체를 만들지 않고 기존 객체를 수정하므로 id가 유지된다.

**식과 문.** Assignment는 expression(식)이 아니라 statement(문)이다. 식과 문은 문법적으로 사용할 수 있는 위치가 엄격히 다르다.

| 구분 | 정의 | 예 |
|--------------|----------------------------------------------------------|----------------------------|
| 식(expression) | 한 개의 객체로 evaluate(평가)될 수 있는 것. 한 개의 객체로 평가되므로 name에 바인딩할 수 있다 | `a + 3`, `b + 2`, `id(a)` |
| 문(statement) | 실행할 수 있는(executable) 최소한의 코드 | `a = 20`, `a += 1`, `del a` |

- Assignment는 문이므로 식이 필요한 자리에 쓸 수 없다. `x = (a = 20)`은 SyntaxError이다.
- Python 3.8부터 assignment expression `:=`가 추가되었다. `print((n := 5))`는 `n`에 `5`를 바인딩하고 `5`를 출력한다.
- `a+3`은 식이지만, 이것만 한 줄에 쓰고 Enter를 입력하면 문(수식문)이 된다.

## 8. Name Resolution 동작 확인

#### 예제 8 — built-in 함수와 같은 이름으로 변수를 만들어 사용하면?

```python
x = id(10)          # 1행
print(x)            # 2행 → 10의 주소
id, int = 10, 20    # 3행
print(id, int)      # 4행 → 10 20
print(id(10))       # 5행 → TypeError: 'int' object is not callable
```

💡 **보충** 3행은 좌변의 name에 우변의 값을 순서대로 바인딩한다. `id = 10`, `int = 20`과 결과가 같다.

| 행 | 동작 | name이 발견되는 namespace | 결과 |
|-----|-----------------------|----------------------|--------------------------------------------------|
| 1, 2 | `id`, `print` 읽기 | global에 없음 → built-in | built-in 함수가 실행된다. `x`는 global에 생성된다 |
| 3 | `id`, `int` 쓰기 | global (현 scope) | global에 `id`, `int`가 생성된다. built-in의 `id`, `int`는 그대로 있다 |
| 4 | `print` 읽기 / `id`, `int` 읽기 | built-in / global | `10 20` 출력 |
| 5 | `id` 읽기 | global | `id`가 int instance `10`이므로 `10(10)`을 실행하는 셈이 된다 |

> [!TIP]
> **답변 — 오류의 원인** `id`와 `int`는 built-in namespace에 있는 built-in 함수와 class의 이름이다. 3행에서 좌변에 쓰이면서 현재 namespace인 global에 등록되었다. 읽기 탐색은 global을 built-in보다 먼저 검색하므로, 이후의 `id`와 `int`는 global에서 발견된다. `id`는 본래의 함수 기능을 잃고 호출할 수 없는 정수 `10`이 되었다. `sum`, `print` 등 다른 built-in name에서도 같은 일이 일어난다. built-in name과 같은 이름을 변수명으로 쓰면 안 되는 이유이다. 3행 실행 후의 상태는 9장 그림 4의 ②이다.

#### 예제 9 — keyword는 built-in 함수명과 달리 name으로 사용할 수 없다

```python
import keyword
print(keyword.kwlist)   # → ['False', 'None', 'True', 'and', ... 'yield']
```

<table>
<tr><th colspan="7">Keywords (35개)</th></tr>
<tr><td><code>False</code></td><td><code>await</code></td><td><code>else</code></td><td><code>import</code></td><td><code>pass</code></td><td><code>and</code></td><td><code>global</code></td></tr>
<tr><td><code>None</code></td><td><code>break</code></td><td><code>except</code></td><td><code>in</code></td><td><code>raise</code></td><td><code>continue</code></td><td><code>is</code></td></tr>
<tr><td><code>True</code></td><td><code>class</code></td><td><code>finally</code></td><td><code>lambda</code></td><td><code>try</code></td><td><code>elif</code></td><td><code>return</code></td></tr>
<tr><td><code>as</code></td><td><code>def</code></td><td><code>from</code></td><td><code>nonlocal</code></td><td><code>while</code></td><td><code>for</code></td><td><code>not</code></td></tr>
<tr><td><code>assert</code></td><td><code>del</code></td><td><code>if</code></td><td><code>or</code></td><td><code>with</code></td><td><code>async</code></td><td><code>yield</code></td></tr>
</table>

- keyword는 문법에 예약된 단어이다. `if = 10`처럼 keyword에 대입하면 실행 전에 `SyntaxError: invalid syntax`가 발생한다. built-in name은 대입이 허용되지만 예제 8의 문제가 생기고, keyword는 대입 자체가 불가능하다.
- ⚠️ **주의** `and`, `continue`, `elif`, `for`, `global`, `is`, `return`도 keyword이며 전체는 35개이다. 3.13.18과 3.15.0b4의 `keyword.kwlist` 실행 결과와 Python 3.15 공식 문서가 일치한다.

## 9. Namespace에서 Name 제거

#### 예제 10 — 등록되지 않은 name 읽기

```python
x = y          # → NameError: name 'y' is not defined
a += 1
print(a, x)
```

> [!TIP]
> **답변 — 결과와 원인** 1행의 우변 `y`를 읽으려고 global과 built-in namespace를 탐색하지만 어디에도 없어 `NameError`가 발생한다. 프로그램은 여기서 멈추므로 2\~3행은 실행되지 않는다. 1행을 지우고 실행해도 2행에서 `NameError: name 'a' is not defined`가 발생한다. `a += 1`은 우변 계산에 `a`의 값을 먼저 읽는데 `a`가 namespace에 없기 때문이다.

#### 예제 11 — del 문의 동작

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

📌 **핵심** `del name`은 쓰기 동작이다. 현재 참조하는 namespace(현 scope)에서만 해당 name을 찾아 삭제한다(5.3절). 따라서 global scope의 코드로는 built-in namespace의 name을 수정하거나 삭제할 수 없다.

#### 📝 요청 반영 — Built-in namespace와 global namespace의 단계별 상태

```mermaid
flowchart LR
    BI["<b>Built-in namespace</b><br>(변하지 않음)<br>─────────<br>id → id 함수<br>print → print 함수<br>int → class int<br>float → class float"]
    G1["<b>① x = id(10) 후</b><br>global<br>─────────<br>x │ id(10) 결과<br>─────────<br>id 읽기 → built-in"]
    G2["<b>② id, int = 10, 20 후</b><br>global<br>─────────<br>x │ id(10) 결과<br>id │ 10<br>int │ 20<br>─────────<br>id 읽기 → global의 10"]
    G3["<b>③ del id, del int 후</b><br>global<br>─────────<br>x │ id(10) 결과<br>─────────<br>id 읽기 → built-in"]
    G4["<b>④ del x 후</b><br>global<br>─────────<br>(name 없음)<br>─────────<br>id 읽기 → built-in"]
    BI ~~~ G1 ==> G2 ==> G3 ==> G4
    classDef bi fill:#dbeafe,stroke:#1d4ed8,color:#111
    classDef bad fill:#fee2e2,stroke:#b91c1c,color:#111
    class BI bi
    class G2 bad
```

*그림 4. 예제 11의 ①\~④ 실행 후 global namespace와 `id` 읽기 탐색 결과. Built-in namespace는 변하지 않는다.*

- ①: `id`가 global에 없어 built-in의 id 함수가 실행된다. 결과 정수가 `x`에 바인딩된다.
- ②: 쓰기는 현 scope에만 적용되므로 `id`, `int`가 global에 생성된다. 이때부터 `id`는 global의 `10`으로 읽힌다(예제 8).
- ③: `del id`, `del int`는 global의 name만 삭제한다. `id` 탐색이 다시 built-in까지 올라가므로 `id(10)`이 정상 실행된다.
- ④: `del x` 이후 `x`는 global과 built-in 어디에도 없으므로 `print(x)`는 `NameError`이다.
- `del float`: `float`은 built-in namespace에만 있다. `del`은 global namespace만 검색하므로 삭제할 name을 찾지 못해 `NameError`가 된다.
