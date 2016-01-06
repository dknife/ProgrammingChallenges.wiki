## 서열 정리

(문제의 출처 - Programming Challenges 알고리즘 트레이닝 북, 스트븐 스키에나/미구엘 레비야 저, 서환수 역, Springer, 한빛미디어)

## 문제

여틀 왕(King Yertle)은 현재 신하들의 서열이 마음에 들지 않는다. 그런데 이 나라의 법은 
신하들의 서열을 바꿀 때는 무조건 한 신하를 최상위 서열에 배치하는 인사발령만 가능하다.
이러한 서열 구조를 여틀 스택이라고 하자. 
다시 이야기하면 여틀 스택은 임의의 원소를 팝(pop)할 수 있고, 그러면 자동으로 이 원소는 스택의 가장 위에 푸시(push)되는 것이다.

우리는 현재 신하들의 서열을 표현하는 하나의 여틀 셔틀 상태를 입력으로 받아서 여틀 왕이 원하는 순서대로 다시 배치하는
가장 빠른 방법을 알고 싶다. 

## 입력

입력은 신하의 숫자를 표현하는 n이 가장 먼저 나타난다.
그리고 그 다음으로 여틀 왕이 원하는 n 명의 신하 서열이 나타난다.
그리고 그 다음에 현재 여틀 스택에 들어있는 신하의 서열이 나타난다.
먼저 나타나는 이름이 여틀 스택의 위에 있는 것이다.

## 출력

여틀 왕이 원하는 상태로 바꾸기 위해 신하들을 pop하는 가장 짧은 방법을 출력한다.

## 입출력의 예

### 입력

3

Yertle

Duke

Sir

Duke

Yertle

Sir

### 출력

Yertle


### 입력

9

Yertle

Earl

Lancelot

Windsor

Eisner

Nixon

Rogers

Perfect

Mack

Yertle

Nixon

Lancelot

Earl

Windsor

Eisner

Rogers

Perfect

Mack

### 출력

Eisner

Windsor

Lancelot

Earl

Yertle
