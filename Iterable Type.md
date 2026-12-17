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

# Python Iterable 타입

<p class="doc-meta"><b>대상</b> Python 입문자 &nbsp;|&nbsp; <b>기준 시점</b> 2026-12-17 (최신 안정판 Python 3.15.3 / 코드 실행 확인: CPython 3.13.18, 3.15.0b4)</p>

**문서 보는 법**

- 회색 배경·실선 상자: **[핵심]**(파랑) 반드시 기억할 규칙, **[주의]**(빨강) 틀리기 쉬운 점·예외, **[코드]**(회색) 직접 실행할 코드.
- 배경 없음·점선 상자: **[보충]**(초록) 이해에 필요한 추가 설명, **[질문 답변]**(보라) 예제가 묻는 질문의 답.
- 한두 문장짜리 내용은 상자 없이 문장 앞에 표시만 붙인다.
- 코드에서 `# →` 뒤는 그 줄의 출력이다. set의 출력 순서는 실행마다 다를 수 있다.

**목차** &nbsp; 1. Iterable 타입의 종류 &nbsp;·&nbsp; 2. Container 생성 &nbsp;·&nbsp; 3. Container의 Item 접근과 수정 &nbsp;·&nbsp; 4. 다중 Container 생성과 Item 접근 &nbsp;·&nbsp; 5. Tuple Pack과 Iterable Unpack &nbsp;·&nbsp; 6. dict view 메서드 &nbsp;·&nbsp; 7. 부분 Unpack 옵션: * &nbsp;·&nbsp; 8. 변환 함수 &nbsp;·&nbsp; 9. Lookup Table 활용 &nbsp;·&nbsp; 10. range 함수

## 1. Iterable 타입의 종류

**Iterable**은 여러 자료를 하나의 집합으로 관리하고, 그 자료를 하나씩 꺼내는 반복 동작을 할 수 있는 타입이다. Iterable은 container, range, iterator로 나뉜다. 이 문서는 사용 빈도가 매우 낮은 `bytes`, `bytearray`, `frozenset`은 다루지 않는다.

<figure>
<svg xmlns="http://www.w3.org/2000/svg" width="736" height="225" viewBox="0 0 491 150.0" role="img" aria-label="Iterable 타입 분류도"><defs><marker id="ah" markerWidth="7" markerHeight="6" refX="6.5" refY="3" orient="auto"><path d="M0,0 L7,3 L0,6 z" fill="#3b82f6"/></marker></defs><path d="M62,76.0 H72.0 V54.0 H82" fill="none" stroke="currentColor" stroke-width="0.7" opacity="0.8"/><path d="M62,76.0 H72.0 V118 H82" fill="none" stroke="currentColor" stroke-width="0.7" opacity="0.8"/><path d="M62,76.0 H72.0 V140 H82" fill="none" stroke="currentColor" stroke-width="0.7" opacity="0.8"/><path d="M152,54.0 H162.0 V32.0 H172" fill="none" stroke="currentColor" stroke-width="0.7" opacity="0.8"/><path d="M152,54.0 H162.0 V74 H172" fill="none" stroke="currentColor" stroke-width="0.7" opacity="0.8"/><path d="M152,54.0 H162.0 V96 H172" fill="none" stroke="currentColor" stroke-width="0.7" opacity="0.8"/><path d="M152,118 H162.0 V118 H172" fill="none" stroke="currentColor" stroke-width="0.7" opacity="0.8"/><path d="M152,140 H162.0 V140 H172" fill="none" stroke="currentColor" stroke-width="0.7" opacity="0.8"/><path d="M264,32.0 H274.0 V22.0 H284" fill="none" stroke="currentColor" stroke-width="0.7" opacity="0.8"/><path d="M264,32.0 H274.0 V52 H284" fill="none" stroke="currentColor" stroke-width="0.7" opacity="0.8"/><path d="M264,74 H274.0 V74 H284" fill="none" stroke="currentColor" stroke-width="0.7" opacity="0.8"/><path d="M264,96 H274.0 V96 H284" fill="none" stroke="currentColor" stroke-width="0.7" opacity="0.8"/><path d="M264,118 H274.0 V118 H284" fill="none" stroke="currentColor" stroke-width="0.7" opacity="0.8"/><path d="M396,22.0 H406.0 V12 H416" fill="none" stroke="currentColor" stroke-width="0.7" opacity="0.8"/><path d="M396,22.0 H406.0 V32 H416" fill="none" stroke="currentColor" stroke-width="0.7" opacity="0.8"/><path d="M396,52 H406.0 V52 H416" fill="none" stroke="currentColor" stroke-width="0.7" opacity="0.8"/><path d="M396,74 H406.0 V74 H416" fill="none" stroke="currentColor" stroke-width="0.7" opacity="0.8"/><path d="M396,96 H406.0 V96 H416" fill="none" stroke="currentColor" stroke-width="0.7" opacity="0.8"/><path d="M396,118 H406.0 V118 H416" fill="none" stroke="currentColor" stroke-width="0.7" opacity="0.8"/><rect x="0" y="62.0" width="62" height="28" fill="rgba(6,182,212,0.22)" stroke="currentColor" stroke-width="0.8"/><text x="31.0" y="74.0" text-anchor="middle" font-family="'Noto Sans CJK KR','Malgun Gothic',sans-serif" font-size="9.5" fill="currentColor" font-weight="bold">Iterable</text><text x="31.0" y="86.0" text-anchor="middle" font-family="'Noto Sans CJK KR','Malgun Gothic',sans-serif" font-size="9.5" fill="currentColor" font-weight="bold">타입</text><rect x="82" y="46.0" width="70" height="16" fill="rgba(6,182,212,0.22)" stroke="currentColor" stroke-width="0.8"/><text x="117.0" y="57.4" text-anchor="middle" font-family="'Noto Sans CJK KR','Malgun Gothic',sans-serif" font-size="9.5" fill="currentColor">Container</text><rect x="82" y="110.0" width="70" height="16" fill="rgba(6,182,212,0.22)" stroke="currentColor" stroke-width="0.8"/><text x="117.0" y="121.4" text-anchor="middle" font-family="'Noto Sans CJK KR','Malgun Gothic',sans-serif" font-size="9.5" fill="currentColor">range</text><rect x="82" y="132.0" width="70" height="16" fill="rgba(6,182,212,0.22)" stroke="currentColor" stroke-width="0.8"/><text x="117.0" y="143.4" text-anchor="middle" font-family="'Noto Sans CJK KR','Malgun Gothic',sans-serif" font-size="9.5" fill="currentColor">Iterator</text><rect x="172" y="24.0" width="92" height="16" fill="rgba(128,128,128,0.22)" stroke="currentColor" stroke-width="0.8"/><text x="218.0" y="35.4" text-anchor="middle" font-family="'Noto Sans CJK KR','Malgun Gothic',sans-serif" font-size="9.5" fill="currentColor">연속형(sequence)</text><rect x="172" y="66.0" width="92" height="16" fill="rgba(128,128,128,0.22)" stroke="currentColor" stroke-width="0.8"/><text x="218.0" y="77.4" text-anchor="middle" font-family="'Noto Sans CJK KR','Malgun Gothic',sans-serif" font-size="9.5" fill="currentColor">집합형(set)</text><rect x="172" y="88.0" width="92" height="16" fill="rgba(128,128,128,0.22)" stroke="currentColor" stroke-width="0.8"/><text x="218.0" y="99.4" text-anchor="middle" font-family="'Noto Sans CJK KR','Malgun Gothic',sans-serif" font-size="9.5" fill="currentColor">매핑형(mapping)</text><rect x="172" y="110.0" width="92" height="16" fill="rgba(128,128,128,0.22)" stroke="currentColor" stroke-width="0.8"/><text x="218.0" y="121.4" text-anchor="middle" font-family="'Noto Sans CJK KR','Malgun Gothic',sans-serif" font-size="9.5" fill="currentColor">연속형(sequence)</text><rect x="284" y="14.0" width="112" height="16" fill="rgba(128,128,128,0.22)" stroke="currentColor" stroke-width="0.8"/><text x="340.0" y="25.4" text-anchor="middle" font-family="'Noto Sans CJK KR','Malgun Gothic',sans-serif" font-size="9.5" fill="currentColor">수정 불가형(immutable)</text><rect x="284" y="44.0" width="112" height="16" fill="rgba(234,179,8,0.30)" stroke="currentColor" stroke-width="0.8"/><text x="340.0" y="55.4" text-anchor="middle" font-family="'Noto Sans CJK KR','Malgun Gothic',sans-serif" font-size="9.5" fill="currentColor">수정 가능형(mutable)</text><rect x="284" y="66.0" width="112" height="16" fill="rgba(234,179,8,0.30)" stroke="currentColor" stroke-width="0.8"/><text x="340.0" y="77.4" text-anchor="middle" font-family="'Noto Sans CJK KR','Malgun Gothic',sans-serif" font-size="9.5" fill="currentColor">수정 가능형(mutable)</text><rect x="284" y="88.0" width="112" height="16" fill="rgba(234,179,8,0.30)" stroke="currentColor" stroke-width="0.8"/><text x="340.0" y="99.4" text-anchor="middle" font-family="'Noto Sans CJK KR','Malgun Gothic',sans-serif" font-size="9.5" fill="currentColor">수정 가능형(mutable)</text><rect x="284" y="110.0" width="112" height="16" fill="rgba(128,128,128,0.22)" stroke="currentColor" stroke-width="0.8"/><text x="340.0" y="121.4" text-anchor="middle" font-family="'Noto Sans CJK KR','Malgun Gothic',sans-serif" font-size="9.5" fill="currentColor">수정 불가형(immutable)</text><rect x="416" y="4.0" width="74" height="16" fill="rgba(249,115,22,0.32)" stroke="currentColor" stroke-width="0.8"/><text x="453.0" y="15.4" text-anchor="middle" font-family="'Noto Sans CJK KR','Malgun Gothic',sans-serif" font-size="9.5" fill="currentColor">문자열(str)</text><rect x="416" y="24.0" width="74" height="16" fill="rgba(249,115,22,0.32)" stroke="currentColor" stroke-width="0.8"/><text x="453.0" y="35.4" text-anchor="middle" font-family="'Noto Sans CJK KR','Malgun Gothic',sans-serif" font-size="9.5" fill="currentColor">튜플(tuple)</text><rect x="416" y="44.0" width="74" height="16" fill="rgba(34,197,94,0.25)" stroke="currentColor" stroke-width="0.8"/><text x="453.0" y="55.4" text-anchor="middle" font-family="'Noto Sans CJK KR','Malgun Gothic',sans-serif" font-size="9.5" fill="currentColor">리스트(list)</text><rect x="416" y="66.0" width="74" height="16" fill="rgba(34,197,94,0.25)" stroke="currentColor" stroke-width="0.8"/><text x="453.0" y="77.4" text-anchor="middle" font-family="'Noto Sans CJK KR','Malgun Gothic',sans-serif" font-size="9.5" fill="currentColor">집합(set)</text><rect x="416" y="88.0" width="74" height="16" fill="rgba(34,197,94,0.25)" stroke="currentColor" stroke-width="0.8"/><text x="453.0" y="99.4" text-anchor="middle" font-family="'Noto Sans CJK KR','Malgun Gothic',sans-serif" font-size="9.5" fill="currentColor">사전(dict)</text><rect x="416" y="110.0" width="74" height="16" fill="rgba(234,179,8,0.14)" stroke="currentColor" stroke-width="0.8"/><text x="453.0" y="121.4" text-anchor="middle" font-family="'Noto Sans CJK KR','Malgun Gothic',sans-serif" font-size="9.5" fill="currentColor">range</text><rect x="172" y="132.0" width="318" height="16" fill="rgba(234,179,8,0.14)" stroke="currentColor" stroke-width="0.8"/><text x="331.0" y="143.4" text-anchor="middle" font-family="'Noto Sans CJK KR','Malgun Gothic',sans-serif" font-size="9.5" fill="currentColor">generator, map, zip, filter, enumerate 등</text></svg>
<figcaption>그림 1. Iterable 타입의 분류. Iterator(generator, map, zip, filter, enumerate 등)는 이 문서에서 다루지 않는다.</figcaption>
</figure>

| 수정 가능성 | 타입 | 분류 | 설명 |
|------------|--------------|--------------|------------------------------------------------------------|
| Immutable | `str`, `tuple` | Sequence 타입 | item이 저장되는 순서가 정해져 있다.<br>index로 개별 item(요소)에 접근할 수 있다.<br>index는 n개 item에 0 ~ (n-1)로 붙는 번호이다 |
| Mutable | `list` | Sequence 타입 | 위와 같음 |
| Mutable | `set` | Set 타입 | 순서가 없다. 개별 item에 접근할 수 없다. 같은 item을 중복 저장할 수 없다 |
| Mutable | `dict` | Mapping 타입 | 순서로 접근하지 않고, key로 개별 item에 접근한다 |

- **Immutable**(수정 불가형): item의 수정, 추가, 삭제가 모두 불가능하다.
- **Mutable**(수정 가능형): item의 수정, 추가, 삭제 중 하나라도 가능하다.
- <b class="t-warn">[주의]</b> Python 3.7부터 `dict`는 item을 넣은 순서를 유지한다. 그래도 순서 번호(index)가 아니라 key로 접근하므로 Mapping 타입으로 분류한다.

## 2. Container 생성

| 타입 | display 기호 | 변환함수(생성자) | 빈 container | item 한 개 | 특징 |
|--------|-------------|---------------|--------------|------------|--------------------------------------|
| `str` | `" "`, `' '` | `str()` | `""`, `''` | `'a'` | item 수정, 추가, 삭제 불가 |
| `tuple` | `( )` | `tuple()` | `()` | `(10,)` | item 수정, 추가, 삭제 불가 |
| `list` | `[ ]` | `list()` | `[]` | `[1]` | 가장 보편적으로 사용, mutable |
| `set` | `{ }` | `set()` | `set()` | `{100}` | 중복 제거, 순서 지정 불가 |
| `dict` | `{k:v}` | `dict()` | `{}` | `{1:2}` | key : value 쌍으로 구성 |

- **display 기호**는 값을 직접 적어 container를 만드는 표기이다. **변환함수**는 같은 이름의 class로, 다른 iterable을 그 타입으로 바꾼다(8장).
- <b class="t-warn">[주의]</b> item이 하나인 tuple은 `(10,)`처럼 쉼표를 붙인다. `(10)`은 괄호로 감싼 정수 `10`이다.
- <b class="t-warn">[주의]</b> 빈 `{}`는 빈 dict이다. 빈 set은 반드시 `set()`으로 만든다.

<div class="box code">

<b class="t-code">[코드] 예제 1 — container의 생성과 built-in 함수</b>

```python
t = (10, 20, 30, 20)
l = [10, 20, 30, 20]
s = {10, 20, 30, 20}
d = {1:2, 'a':10, 'Hello':'Kim'}

print(type(t), t, len(t), max(t), sum(t))  # → <class 'tuple'> (10, 20, 30, 20) 4 30 80
print(type(l), l, len(l), min(l), sum(l))  # → <class 'list'> [10, 20, 30, 20] 4 10 80
print(type(s), s, len(s), min(s), sum(s))  # → <class 'set'> {10, 20, 30} 3 10 60
print(type(d), d, len(d))                  # → <class 'dict'> {1: 2, 'a': 10, 'Hello': 'Kim'} 3

t, l, s, d = (), [], set(), {}
print(t, l, s, d)                          # → () [] set() {}

t, l, s, d = (10,), [1], {2}, {1:2}
print(t, l, s, d)                          # → (10,) [1] {2} {1: 2}
```

</div>

- `len`(item 개수), `max`(최댓값), `min`(최솟값), `sum`(합)은 iterable에 쓰는 built-in 함수이다. `for` 문 없이 개수, 최대, 최소, 합을 구한다.
- set은 중복된 `20`을 하나만 남긴다. 그래서 `len(s)`는 3, `sum(s)`는 60이다.
- dict의 `len`은 key : value 쌍의 개수이다. dict는 형태가 특이하므로 6장과 8.2절에서 따로 다룬다.
- <b class="t-warn">[주의]</b> 6행 끝의 `sum(t)`를 list에 맞게 `sum(l)`로 고쳤다. 두 값이 같아 출력은 80으로 동일하다.

## 3. Container의 Item 접근과 수정

### 3.1 Item 접근

`c[0]`처럼 container 뒤에 `[ ]`를 붙이는 표기를 **subscription**이라 한다. 타입마다 `[ ]` 안에 넣는 값이 다르다.

| 타입 | 접근 방법 |
|---|---|
| `str`, `tuple`, `list` | index(item 번호)로 접근 |
| `dict` | key로 접근 |
| `set` | 개별 접근 불가 |

<div class="box code">

<b class="t-code">[코드] 예제 2 — `[ ]`로 item에 접근</b>

```python
c = 'Hello'
t = (1, 3.14, 'name')
l = [1, 3.14, 'name']
k = {'id':1, 2:3.14, 'tag':'name'}
s = {1, 3.14, 'name', 1, 3.14}

print(c[0], c[1], c[-1], c[-2])   # → H e o l
print(t[0], t[1], t[-1], t[-2])   # → 1 3.14 name 3.14
print(l[0], l[1], l[-1], l[-2])   # → 1 3.14 name 3.14
print(k['id'], k[2], k['tag'])    # → 1 3.14 name
print(s)                          # → {1, 3.14, 'name'}
```

</div>

- `k[2]`의 `2`는 index가 아니라 key이다. dict `k`에 key `2`가 있어 그 value `3.14`를 가져온다.
- set은 저장 순서가 정해져 있지 않으므로 index 연산을 할 수 없다. `s[0]`은 `TypeError: 'set' object is not subscriptable`이다. 그래서 `print(s)`로 전체만 출력한다.

**Index**는 item의 순서를 나타내는 정수이다.

| 음수 index | -5 | -4 | -3 | -2 | -1 |
|---|---|---|---|---|---|
| `con` = | `item_0` | `item_1` | `item_2` | `item_3` | `item_4` |
| 양수 index | 0 | 1 | 2 | 3 | 4 |

- 양수 index는 0부터 시작해 1씩 증가하며, (item 개수 - 1)까지만 쓸 수 있다.
- 음수 index는 뒤에서부터 센다. -1이 마지막 item이다.
- 허용 범위를 벗어난 index를 쓰면 `IndexError`가 발생한다. 예: `c[5]` → `IndexError: string index out of range`.

### 3.2 Mutable container의 item 수정

`list`와 `dict`는 mutable이므로 `[ ]`로 지정한 item에 새 값을 대입해 수정할 수 있다.

<div class="box code">

<b class="t-code">[코드] 예제 3 — 오류 코드를 제거하고 원인을 분석하라</b>

```python
c = 'Hello'
t = (1, 3.14, 'name')
l = [1, 3.14, 'name']
k = {'id':1, 1:3.14, 'tag':'name'}
print(c, t, l, k, sep = '\n')

c[0] = 'K'      # 오류: 제거 대상
t[1] = 5.125    # 오류: 제거 대상
l[2] = 'score'
k['id'] = 100
print(c, t, l, k, sep = '\n')
```

</div>

<div class="box ans">

<b class="t-ans">[질문 답변] 오류 코드와 원인.</b> `c[0] = 'K'`와 `t[1] = 5.125`가 오류이다. `str`과 `tuple`은 immutable이라 item에 대입할 수 없으므로 `TypeError: 'str' object does not support item assignment`(tuple은 `'tuple' object ...`)가 발생한다. 두 줄을 지우고 실행한 결과는 다음과 같다. `l`의 마지막 item과 `k`의 key `'id'`의 value만 바뀐다.

```text
Hello
(1, 3.14, 'name')
[1, 3.14, 'name']
{'id': 1, 1: 3.14, 'tag': 'name'}
Hello
(1, 3.14, 'name')
[1, 3.14, 'score']
{'id': 100, 1: 3.14, 'tag': 'name'}
```

</div>

set은 `[ ]`로 item에 접근할 수 없으므로 개별 item에 대입할 수도 없다.

<div class="box ans">

<b class="t-ans">[질문 답변] 그런데 왜 set은 mutable인가?</b> mutable은 수정, 추가, 삭제 중 하나라도 가능하면 해당한다. set은 개별 item 수정은 불가능하지만 item의 추가와 삭제는 가능하다. 예: `s = {1, 2}` → `s.add(3)` → `s.remove(1)` → `print(s)`는 `{2, 3}`.

| 타입 | 수정 | 추가 | 삭제 | 분류 |
|---|---|---|---|---|
| `str`, `tuple` | 불가 | 불가 | 불가 | immutable |
| `list`, `dict` | 가능 | 가능 | 가능 | mutable |
| `set` | 불가 | 가능 | 가능 | mutable |

</div>

## 4. 다중 Container 생성과 Item 접근

**다중 container**는 container 안에 container를 item으로 저장한 구조이다. tuple과 list의 item에는 container를 포함해 어떤 타입이든 넣을 수 있다.

<b class="t-ans">[질문 답변]</b> `[[1,2,3],[1,2],[3]]`도 가능하다. 다차원 구조라도 m×n처럼 크기가 고정될 필요가 없다.

<div class="box code">

<b class="t-code">[코드] 예제 6 — 다중 container의 인쇄 결과를 예측하라</b>

```python
t1 = ((1, 3.14, 'name'), (10,),  ('kim', 30, 5.12))
t2 = ([1, 3.14, 'name'], 'Yoon', {'a':1, 'b':3.14})
l1 = [[1, 3.14, 'name'], [10],   ['kim', 30, 5.12]]
l2 = [(1, 3.14, 'name'), 'Yoon', {'a':1, 'b':3.14}]

print(t1, t2, sep = '\n')
print(t1[0][0],      t1[-1][-1])
print(t2[0][2][3],   t2[2]['b'])

print(l1, l2, sep = '\n')
print(l1[0][0],      l1[-1][-1])
print(l2[0][2][3],   l2[2]['b'])
```

</div>

`[ ]`를 이어 쓰면 바깥 container부터 한 단계씩 안으로 들어간다. `t2`를 예로 들면 다음과 같다.

| 식 | 결과 | 타입 |
|--------------|--------------------------------------------------------|------------------------------|
| `t2` | `([1, 3.14, 'name'], 'Yoon', {'a': 1, 'b': 3.14})` | `tuple` |
| `t2[0]` | `[1, 3.14, 'name']` | `list` |
| `t2[0][0]` | `1` | `int` |
| `t2[0][2]` | `'name'` | `str` |
| `t2[0][2][3]` | `'e'` | `str` (`'name'`의 index 3) |
| `t2[2]['b']` | `3.14` | `float` (dict `t2[2]`의 key `'b'`) |

<div class="box ans">

<b class="t-ans">[질문 답변] 인쇄 결과.</b>

```text
((1, 3.14, 'name'), (10,), ('kim', 30, 5.12))
([1, 3.14, 'name'], 'Yoon', {'a': 1, 'b': 3.14})
1 5.12
e 3.14
[[1, 3.14, 'name'], [10], ['kim', 30, 5.12]]
[(1, 3.14, 'name'), 'Yoon', {'a': 1, 'b': 3.14}]
1 5.12
e 3.14
```

</div>

<div class="box warn">

<b class="t-warn">[주의] set의 item과 dict의 key에 쓸 수 없는 값.</b> set의 item과 dict의 key는 서로 겹치지 않아야(unique) 하며 mutable 값을 허용하지 않는다. 따라서 `list`, `set`, `dict`는 set의 item이나 dict의 key가 될 수 없다.

- 예: `{[1, 2]}` → `TypeError: unhashable type: 'list'`. 3.15에서는 `TypeError: cannot use 'list' as a set element (unhashable type: 'list')`로 표시된다.
- tuple이라도 안에 list가 들어 있으면 쓸 수 없다. 예: `{(1, [2]): 1}` → `TypeError`. 정확한 조건은 객체가 hashable(값이 바뀌지 않아 고정된 해시값을 갖는 성질)이어야 한다는 것이다.

</div>

## 5. Tuple Pack과 Iterable Unpack

### 5.1 Pack과 unpack

- **Pack**: 쉼표(`,`)로 구분한 여러 값을 하나의 tuple로 묶는다. tuple은 원래 `( )`로 감싸야 하지만, 괄호를 생략하고 값을 나열해도 tuple로 인식된다.
- **Unpack**: 하나의 묶음에 들어 있는 값을 분리해 여러 변수에 대입한다. 좌변 변수의 개수와 우변 item의 개수가 같아야 한다. 다르면 `ValueError`가 발생한다.

<div class="box code">

<b class="t-code">[코드] 예제 7 — pack과 unpack</b>

```python
t1 = (1, 2, 3)
print( type(t1), t1 )      # → <class 'tuple'> (1, 2, 3)

t2 = 1, 2, 3               # 괄호 없이 나열: pack
print( type(t2), t2 )      # → <class 'tuple'> (1, 2, 3)

t3 = "kim", "lee", "lew"
print( type(t3), t3 )      # → <class 'tuple'> ('kim', 'lee', 'lew')

t4 = 1, 2, 3
a, b, c = t4               # unpack
print(a, b, c)             # → 1 2 3

a, b, c = "kim"            # str unpack
print(a, b, c)             # → k i m
```

</div>

- `a, b, c = 1, 3.14, "kim"`은 우변이 tuple로 pack되고, 좌변이 그 tuple을 unpack해 대입받는다.
- <b class="t-warn">[주의]</b> 소수점을 쉼표로 잘못 써서 `a, b, c = 1, 3,14, "kim"`이 되면 우변 item이 4개가 되어 `ValueError: too many values to unpack (expected 3)`이 발생한다. 3.15에서는 메시지 끝에 `, got 4)`가 붙는다.
- str은 iterable이 필요한 위치(unpack의 우변 등)에서는 개별 글자의 집합(container)으로 처리된다. 그 밖의 위치에서는 하나의 문자열로 처리된다.

### 5.2 Pack, unpack 활용: swap

<div class="box code">

<b class="t-code">[코드] 예제 8 — a, b 값을 서로 바꾸는 swap을 한 줄로 작성하라</b> (`temp` 같은 임시 변수 없이)

```python
a = 10
b = 20
print(a, b)     # → 10 20
a, b = b, a     # swap 코드
print(a, b)     # → 20 10
```

</div>

<div class="box ans">

<b class="t-ans">[질문 답변] `a, b = b, a`의 동작.</b> ① 우변 `b, a`가 먼저 평가되어 tuple `(20, 10)`으로 pack된다. ② 이 tuple이 좌변으로 unpack되어 `a`에 `20`, `b`에 `10`이 대입된다. 우변을 모두 평가한 뒤 대입하므로 임시 변수가 필요 없다.

</div>

### 5.3 모든 iterable 타입의 unpack

Iterable 타입은 모두 unpack할 수 있다. set은 순서가 보장되지 않으므로 중복 제거와 집합 연산 같은 특수 용도에만 사용한다.

<div class="box code">

<b class="t-code">[코드] 예제 9 — iterable 타입별 unpack</b>

```python
t1, t2, t3 = (1,2,3)
l1, l2, l3 = [1,2,3]
s1, s2, s3 = {1,2,3}                  # 대입되는 순서를 알 수 없다
d1, d2, d3 = {'a':1, 'b':2, 'c':3}
c1, c2, c3 = 'str'
print(t1,t2,t3,l1,l2,l3,s1,s2,s3,d1,d2,d3,c1,c2,c3)
# → 1 2 3 1 2 3 1 2 3 a b c s t r
```

</div>

- <b class="t-ans">[질문 답변]</b> dict를 unpack하면 key 값들만 unpack된다. 그래서 `d1, d2, d3`은 `'a' 'b' 'c'`이다.
- <b class="t-warn">[주의]</b> `{1,2,3}`이 `1 2 3` 순서로 나온 것은 우연이다. 문자열 set은 실행할 때마다 순서가 바뀐다. 예: `x, y, z = {'b','a','c'}` 결과가 3.13.18에서는 `b c a`, 3.15.0b4에서는 `a c b`로 나왔다.

## 6. dict view 메서드

dict는 key와 value가 쌍으로 구성된 구조이다. **dict view 메서드**는 dict에서 원하는 요소만 추출한다.

| 메서드 | 추출 대상 | 반환 타입 |
|---|---|---|
| `d.keys()` | key | `dict_keys` |
| `d.values()` | value | `dict_values` |
| `d.items()` | key와 value를 tuple 쌍으로 | `dict_items` |

세 반환 타입은 각각 별도의 타입이며 모두 iterable이다. 그래서 unpack할 수 있다.

<div class="box code">

<b class="t-code">[코드] 예제 10 — `.keys()`, `.values()`, `.items()`</b>

```python
d = {'a':1, 'b':2}

k = d.keys()
v = d.values()
i = d.items()

print(type(k), k, *k)   # → <class 'dict_keys'> dict_keys(['a', 'b']) a b
print(type(v), v, *v)   # → <class 'dict_values'> dict_values([1, 2]) 1 2
print(type(i), i, *i)
# → <class 'dict_items'> dict_items([('a', 1), ('b', 2)]) ('a', 1) ('b', 2)

a1, a2 = d.keys()       # dict view도 iterable이므로 unpack 가능
b1, b2 = d.values()
c1, c2 = d.items()
print(a1, a2, b1, b2, c1, c2)   # → a b 1 2 ('a', 1) ('b', 2)
```

</div>

- **Unpack argument**: 함수에 `*iterable` 형식으로 전달하면 item들이 unpack되어 따로따로 전달된다. 예: `print(*[1,3,4])`는 `print(1,3,4)`와 같은 결과 `1 3 4`를 출력한다. `*`는 주로 이처럼 함수 인자로 넘길 때 사용한다.
- <b class="t-warn">[주의]</b> `dict_keys`, `dict_values`, `dict_items`는 index 연산을 할 수 없다. `k[0]` → `TypeError: 'dict_keys' object is not subscriptable`. 특정 위치의 값이 필요하면 `list(k)[0]`처럼 list로 변환한다.

## 7. 부분 Unpack 옵션: `*`

container 자료를 모두 unpack해 저장하면 불편할 때가 있다. 이때는 필요한 자료만 변수에 unpack하고, 나머지 자료는 변수 앞에 `*`를 붙인 변수 하나에 모아 둔다.

<div class="box code">

<b class="t-code">[코드] 예제 11 — unpack 옵션 `*`의 용법</b>

```python
t = (10, 20, 30, 40, 50)
a, *b = t
print(a, b)              # → 10 [20, 30, 40, 50]
*a, b = t
print(a, b)              # → [10, 20, 30, 40] 50
a, b, *c, d, e = t
print(a, b, c, d, e)     # → 10 20 [30] 40 50
a, b, c, *d, e, f = t
print(a, b, c, d, e, f)  # → 10 20 30 [] 40 50
```

</div>

<div class="box ans">

<b class="t-ans">[질문 답변] 부분 unpack된 변수들의 타입은?</b> `*`가 없는 변수에는 item이 하나씩 그대로 대입된다. 위 예에서는 모두 `int`이다.

<b class="t-ans">[질문 답변] `*`로 남은 item들을 받은 변수의 타입은?</b> 항상 `list`이다. unpack 대상이 tuple이어도, 받은 item이 하나뿐이거나 없어도 list이다(`[30]`, `[]`).

</div>

<div class="box key">

<b class="t-key">[핵심] `*` 사용 규칙</b>

- `*`를 붙일 수 있는 변수는 하나뿐이다. `a, *b, c, *d = t` → `SyntaxError: multiple starred expressions in assignment`.
- `*`가 붙은 변수는 비어 있어도 된다. `*`가 없는 변수는 반드시 값을 하나씩 배정받아야 한다. 부족하면 오류이다. 예: `a, b, c, d, e, *f, g = t` → `ValueError: not enough values to unpack (expected at least 6, got 5)`.

</div>

## 8. 변환 함수

### 8.1 Container 변환 함수

`str`, `tuple`, `list`, `set`, `dict`는 타입 이름이자 class 이름이며 변환함수 이름이다. 따라서 다른 iterable을 원하는 container 타입으로 변환할 수 있다.

- `str()`은 iterable뿐 아니라 어떤 객체든 전달받으면, 그 객체를 화면에 표시되는 모양 그대로의 문자열로 바꾼다. 다중 container이든 아니든 전체가 하나의 문자열이 된다.
- 다중 container를 `tuple()`, `list()`로 변환하면 item은 그대로 두고 가장 바깥 container만 바뀐다.

<div class="box code">

<b class="t-code">[코드] 예제 13 — 타입 변환</b>

```python
t1 = (1,2,3,4)
t2 = ((1,2,3),(4,8),(1,2,3),(6,))
l1 = [1,2,3,4,4,4,5]
l2 = [[1,2,3],[4,8],[6],[4,8]]

a, b, c = str(3.14), str(t1), str(t2)
d, e    = str(l1),   str(l2)
print(a, b, c, d, e, sep='\n')
print()

t3, t4 = tuple(l1), tuple(l2)
l3, l4 = list(l1),  list(l2)
print(t3, t4, l3, l4, sep='\n')
```

</div>

```text
3.14
(1, 2, 3, 4)
((1, 2, 3), (4, 8), (1, 2, 3), (6,))
[1, 2, 3, 4, 4, 4, 5]
[[1, 2, 3], [4, 8], [6], [4, 8]]

(1, 2, 3, 4, 4, 4, 5)
([1, 2, 3], [4, 8], [6], [4, 8])
[1, 2, 3, 4, 4, 4, 5]
[[1, 2, 3], [4, 8], [6], [4, 8]]
```

- <b class="t-warn">[주의]</b> 앞의 5줄은 겉모양만 container이고 실제로는 모두 `str`이다. 예: `b`는 글자 12개짜리 문자열 `'(1, 2, 3, 4)'`이며 `b[0]`은 `'('`이다.
- `t4`는 바깥만 tuple로 바뀌고 안쪽 item은 list 그대로이다.

### 8.2 dict 변환 함수

`dict()`는 key, value 쌍을 받아야 dict를 생성한다. 전달된 쌍을 순서대로 item으로 만들며, 새로 들어온 key가 없으면 생성하고 이미 있으면 value를 갱신한다.

<div class="box code">

<b class="t-code">[코드] 예제 15 — dict 변환</b>

```python
l1 = [['a',1],['b',2],['c',3]]
t1 = (('a',10),(1,5),(3.14,'A'))       # key는 mutable만 아니면 모두 가능
x = dict(l1), dict(t1)
print(*x, sep='\n')
# → {'a': 1, 'b': 2, 'c': 3}
# → {'a': 10, 1: 5, 3.14: 'A'}

l2 = [['a',10],('c',20),['c',40]]
t2 = (['a',10],('a',5),('c',40))       # 같은 key는 갱신, 새 key는 생성
x = dict(l2), dict(t2)
print(*x, sep='\n')
# → {'a': 10, 'c': 40}
# → {'a': 5, 'c': 40}

t3 = (((1,2), 'abc'), ((3,4,5), 10))
print(dict(t3))                        # → {(1, 2): 'abc', (3, 4, 5): 10}

d = dict(a = 10, b = 3.5, xy = 'kim')  # (변수 = 값) 형식
print(d)                               # → {'a': 10, 'b': 3.5, 'xy': 'kim'}
```

</div>

- `x = dict(l1), dict(t1)`은 두 dict가 tuple로 pack되어 `x`에 대입된다. `print(*x, sep='\n')`은 이를 unpack해 한 줄에 하나씩 출력한다(6장).
- 쌍을 감싸는 container는 list와 tuple을 섞어도 된다(`l2`, `t2`).
- `(변수 = 값)` 형식으로 전달하면 변수 이름이 문자열 key가 된다. 이때 key는 변수 이름 규칙을 따라야 한다.
- <b class="t-warn">[주의]</b> 각 쌍은 item이 정확히 2개여야 한다. 예: `dict([('a',1,2)])` → `ValueError: dictionary update sequence element #0 has length 3; 2 is required`.
- <b class="t-warn">[주의]</b> 같은 자료를 set으로 바꿀 때는 차이가 있다. `set(l1)`은 item인 list가 mutable이므로 `TypeError`이다(4장 [주의]). `set(t1)`은 가능하지만 item 순서는 정해지지 않는다. 예: `{('a', 10), (3.14, 'A'), (1, 5)}`.

## 9. Lookup Table 활용

**Lookup table**은 조건이나 입력값을 index 또는 key로 삼아 결과를 바로 꺼내도록 미리 만들어 둔 container이다.

<div class="box code">

<b class="t-code">[코드] 예제 16 — 0 또는 양수이면 HIGH, 음수이면 LOW를 인쇄하는 코드 분석</b>

```python
n = 10
t = ('LOW', 'HIGH')
print(t[n >= 0])       # → HIGH

d = {False : 'LOW', True : 'HIGH'}
print(d[n >= 0])       # → HIGH
```

</div>

<div class="box ans">

<b class="t-ans">[질문 답변] 코드 분석.</b> `n >= 0`은 `True` 또는 `False`이다. `True`는 정수 `1`, `False`는 정수 `0`과 같은 값으로 취급된다. ① tuple: `n`이 10이면 `t[True]`, 즉 `t[1]`이 되어 `'HIGH'`이다. 음수이면 `t[0]`인 `'LOW'`이다. ② dict: `True`, `False`를 key로 써서 같은 결과를 얻는다. dict의 key는 mutable(`list`, `set`, `dict`)만 아니면 어떤 타입이든 쓸 수 있다. `n = -3`으로 바꾸면 두 줄 모두 `LOW`를 출력한다.

</div>

<div class="box code">

<b class="t-code">[코드] 예제 17 — 과일 이름을 입력받아 과일 코드를 인쇄하라</b>

과일별 코드는 apple 10, mango 12, orange 17이다. 입력 `apple` → 출력 `10`, 입력 `orange` → 출력 `17`.

```python
s = input()
t = {'apple' : 10, 'mango' : 12, 'orange' : 17}
print(t[s])
```

</div>

- 코드 값이 규칙적인 숫자가 아니면 dict로 lookup table을 만들면 편리하다. 과일마다 `if`, `else`로 비교하는 것보다 코드가 짧고, 과일이 늘어도 dict에 한 쌍만 추가하면 된다.
- <b class="t-warn">[주의]</b> 표에 없는 이름(예: `kiwi`)을 입력하면 `KeyError`가 발생한다. `print(t.get(s, '없는 과일'))`처럼 `get` 메서드를 쓰면 key가 없을 때 두 번째 인자를 돌려준다.

## 10. range 함수

### 10.1 range의 생성

Built-in 함수 `range`는 규칙적으로 연속된 정수를 만드는 iterable(immutable sequence)을 생성한다. 같은 값을 tuple이나 list로 저장하는 것보다 메모리 측면에서 유리하다.

| 함수 | 예 | 생성되는 값 |
|--------------------------|--------------------|------------------------------------------------------|
| `range(stop)` | `range(10)` | 0 ~ 9: `0 1 2 3 4 5 6 7 8 9` |
| `range(start, stop)` | `range(5, 10)` | 5 ~ 9: `5 6 7 8 9` |
| `range(start, stop, step)` | `range(0, 10, 2)` | 0 ~ 9 사이에서 2씩 증가: `0 2 4 6 8` |
| `range(start, stop, step)` | `range(10, 1, -2)` | 10 ~ 2 사이에서 2씩 감소: `10 8 6 4 2` |

<b class="t-key">[핵심]</b> `stop` 값은 생성되지 않는다. `start`를 생략하면 0, `step`을 생략하면 1이다.

<div class="box code">

<b class="t-code">[코드] 예제 18 — range 객체와 크기</b>

```python
import sys

print(range(5))                           # → range(0, 5)
print(sys.getsizeof(range(100)))          # → 48
print(sys.getsizeof(range(100000000)))    # → 48
```

</div>

- range는 값 자체가 아니라 생성 규칙(start, stop, step)이다. 그래서 출력하면 item들이 아니라 range 자체가 인쇄된다.
- `sys.getsizeof(객체)`는 그 객체가 메모리에서 차지하는 크기를 byte 단위로 반환한다. `import sys`로 `sys` 모듈을 먼저 불러와야 쓸 수 있다.
- range는 규칙만 저장하므로 범위나 item 수와 무관하게 크기가 같다. <b class="t-add">[보충]</b> 비교: `list(range(100))`은 856 byte이다(3.13.18, 3.15.0b4, 64-bit 환경에서 확인).

### 10.2 range의 속성

`range()`는 `range` 타입을 반환하며, range는 iterable 타입이다. 따라서 다른 container(`list`, `tuple`, `str`, `set`, `dict` 등)와 마찬가지로 index 접근, unpack, unpack argument에 활용할 수 있다.

- step이 양수: start부터 step씩 증가하며, stop과 같거나 커지면 종료한다.
- step이 음수: start부터 step씩 감소하며, stop과 같거나 작아지면 종료한다.

<div class="box code">

<b class="t-code">[코드] 예제 19 — range의 활용</b>

```python
a = range(1,5)
b, c = range(2)
d, *e, f = a

print(a[1], b, c)          # → 2 0 1
print(d, e, f)             # → 1 [2, 3] 4
print(a)                   # → range(1, 5)
print(*a)                  # → 1 2 3 4     range도 unpack argument 가능

print(*range(5))           # → 0 1 2 3 4
print(*range(2,5))         # → 2 3 4
print(*range(0,6,2))       # → 0 2 4
print(*range(4,-1,-1))     # → 4 3 2 1 0
```

</div>

- <b class="t-warn">[주의]</b> 종료 조건을 처음부터 만족하면 값이 하나도 생성되지 않는다. 예: `range(5, 1)`은 step이 1(증가)인데 start 5가 이미 stop 1보다 크므로 비어 있다. 감소하려면 `range(5, 1, -1)`로 쓴다.
- range는 immutable이므로 `a[1] = 9`는 `TypeError`이다.
