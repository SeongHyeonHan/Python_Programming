# Python_Programming

Python 입문자를 위한 학습 문서 모음이다. 아래 목차의 항목을 클릭하면 해당 문서의 해당 장으로 바로 이동한다.

| 문서 | 주제 |
|---|---|
| [02. Object와 Name Binding](02.%20Object%20NameBinding.md) | Object, Class, Instance, Namespace, Name Resolution |
| [03. Iterable 타입](03.%20Iterable%20Type.md) | Container 생성과 접근, Pack/Unpack, 변환 함수, range |
| [04. Container의 구조와 연산](04.%20Container%20Structure.md) | Slot 구조, Multiple Binding, Slicing, copy |
| [05. 주요 Built-in 함수](05.%20Built-In%20Functions.md) | 숫자·Iterable 관련 함수, Sequence 메서드, map/filter/zip/enumerate, Iterator |
| [06. 사용자 정의 함수와 Parameter](06.%20Function%20Parameter.md) | 함수 정의와 호출, return, Local/Global Namespace, global, Parameter 종류 |
| [07. Lambda 식](07.%20Lambda%20Expression.md) | 이름 없는 함수, min/max/sorted의 key, 정렬 기준 지정 |

## 02. Python Object와 Name Binding

1. [Object, Class, Instance](02.%20Object%20NameBinding.md#1-object-class-instance)
2. [Object의 요소와 관련된 built-in 함수](02.%20Object%20NameBinding.md#2-object의-요소와-관련된-built-in-함수)
3. [Method와 Attribute의 Referencing](02.%20Object%20NameBinding.md#3-method와-attribute의-referencing)
4. [변수의 실체와 Name](02.%20Object%20NameBinding.md#4-변수의-실체와-name)
5. [Namespace와 Name Resolution](02.%20Object%20NameBinding.md#5-namespace와-name-resolution)
6. [Namespace 동작](02.%20Object%20NameBinding.md#6-namespace-동작)
7. [Assignment와 Name Binding](02.%20Object%20NameBinding.md#7-assignment와-name-binding)
8. [Name Resolution 동작 확인](02.%20Object%20NameBinding.md#8-name-resolution-동작-확인)
9. [Namespace에서 Name 제거](02.%20Object%20NameBinding.md#9-namespace에서-name-제거)

## 03. Python Iterable 타입

1. [Iterable 타입의 종류](03.%20Iterable%20Type.md#1-iterable-타입의-종류)
2. [Container 생성](03.%20Iterable%20Type.md#2-container-생성)
3. [Container의 Item 접근과 수정](03.%20Iterable%20Type.md#3-container의-item-접근과-수정)
4. [다중 Container 생성과 Item 접근](03.%20Iterable%20Type.md#4-다중-container-생성과-item-접근)
5. [Tuple Pack과 Iterable Unpack](03.%20Iterable%20Type.md#5-tuple-pack과-iterable-unpack)
6. [dict view 메서드](03.%20Iterable%20Type.md#6-dict-view-메서드)
7. [부분 Unpack 옵션: *](03.%20Iterable%20Type.md#7-부분-unpack-옵션-)
8. [변환 함수](03.%20Iterable%20Type.md#8-변환-함수)
9. [Lookup Table 활용](03.%20Iterable%20Type.md#9-lookup-table-활용)
10. [range 함수](03.%20Iterable%20Type.md#10-range-함수)

## 04. Python Container의 구조와 연산

1. [Container의 Slot 구조](04.%20Container%20Structure.md#1-container의-slot-구조)
2. [str Container의 구조](04.%20Container%20Structure.md#2-str-container의-구조)
3. [다중 Container의 구조](04.%20Container%20Structure.md#3-다중-container의-구조)
4. [Mutable Container의 Item 변경과 추가](04.%20Container%20Structure.md#4-mutable-container의-item-변경과-추가)
5. [Container의 Multiple Binding](04.%20Container%20Structure.md#5-container의-multiple-binding)
6. [Sequence 타입의 +, * 연산](04.%20Container%20Structure.md#6-sequence-타입의---연산)
7. [Sequence 타입의 Slicing 연산](04.%20Container%20Structure.md#7-sequence-타입의-slicing-연산)
8. [Mutable Sequence 타입의 연산과 메서드](04.%20Container%20Structure.md#8-mutable-sequence-타입의-연산과-메서드)
9. [list의 copy 메서드와 copy 모듈](04.%20Container%20Structure.md#9-list의-copy-메서드와-copy-모듈)
10. [Item 존재 여부 판단: in, not in](04.%20Container%20Structure.md#10-item-존재-여부-판단-in-not-in)

## 05. Python 주요 Built-in 함수

1. [Iterable이 아닌 객체에 쓰는 Built-in 함수](05.%20Built-In%20Functions.md#1-iterable이-아닌-객체에-쓰는-built-in-함수)
2. [Iterable 관련 Built-in 함수](05.%20Built-In%20Functions.md#2-iterable-관련-built-in-함수)
3. [Sequence 타입 메서드](05.%20Built-In%20Functions.md#3-sequence-타입-메서드)
4. [Iterator를 반환하는 Built-in 함수](05.%20Built-In%20Functions.md#4-iterator를-반환하는-built-in-함수)
5. [개수가 지정되지 않은 정수들의 합](05.%20Built-In%20Functions.md#5-개수가-지정되지-않은-정수들의-합)
6. [Iterator의 개념](05.%20Built-In%20Functions.md#6-iterator의-개념)
7. [자습 문제: 성적 집계](05.%20Built-In%20Functions.md#7-자습-문제-성적-집계)

## 06. Python 사용자 정의 함수와 Parameter

1. [함수의 정의와 호출](06.%20Function%20Parameter.md#1-함수의-정의와-호출)
2. [함수의 종료](06.%20Function%20Parameter.md#2-함수의-종료)
3. [함수의 Parameter](06.%20Function%20Parameter.md#3-함수의-parameter)
4. [함수의 값 Return](06.%20Function%20Parameter.md#4-함수의-값-return)
5. [함수의 호출과 복귀 시 namespace의 변화](06.%20Function%20Parameter.md#5-함수의-호출과-복귀-시-namespace의-변화)
6. [Name의 Resolution 규정](06.%20Function%20Parameter.md#6-name의-resolution-규정)
7. [global 키워드](06.%20Function%20Parameter.md#7-global-키워드)
8. [함수의 argument와 변수 사용](06.%20Function%20Parameter.md#8-함수의-argument와-변수-사용)
9. [전역, 지역 Namespace 확인](06.%20Function%20Parameter.md#9-전역-지역-namespace-확인)
10. [다양한 함수 Parameter](06.%20Function%20Parameter.md#10-다양한-함수-parameter)

## 07. Python Lambda 식

1. [Lambda 식으로 이름 없는 함수 만들기](07.%20Lambda%20Expression.md#1-lambda-식으로-이름-없는-함수-만들기)
2. [Lambda 함수의 사용 예](07.%20Lambda%20Expression.md#2-lambda-함수의-사용-예)
3. [min 함수의 비교 대상 지정](07.%20Lambda%20Expression.md#3-min-함수의-비교-대상-지정)
4. [min, max 함수의 key Parameter](07.%20Lambda%20Expression.md#4-min-max-함수의-key-parameter)
5. [sorted 함수의 정렬 기준 전달](07.%20Lambda%20Expression.md#5-sorted-함수의-정렬-기준-전달)
6. [Lambda 활용 연습](07.%20Lambda%20Expression.md#6-lambda-활용-연습)
