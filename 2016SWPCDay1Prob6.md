## 암호깨기 II (Crypt Kicker II)

(문제의 출처 - Programming Challenges 알고리즘 트레이닝 북, 스트븐 스키에나/미구엘 레비야 저, 서환수 역, Springer, 한빛미디어)

## 문제

텍스트를 암호화하는 방법 중에 보안상 취약하긴 하지만 흔하게 쓰이는 방법으로 알파벳 글자를 다른 글자로 바꾸는 방법이 있다. 즉 알파벳의 각 글자가 다른 글자로 치환된다. 암호화된 것을 다시 원래대로 되돌릴 수 있으려면 두 개의 서로 다른 글자가 같은 글자로 치환되지 않아야 한다.

알려진 평문 공격법(known plain text attack)이라는 강력한 암호 분석 방법이 있다. 알려진 평문 공격법은 상대방이 암호화했다는 것을 알고 있는 구문이나 문장을 바탕으로 암호화된 텍스트를 관찰해 인코딩 방법을 유추하는 것이다.

여러 줄의 텍스트가 주어졌을 때, 모든 텍스트가 같은 치환 방법을 사용한다고 가정하고, 그 중 한 줄은 the quick brown fox jumps over the lazy dog이라는 평면을 암호화한 것이라는 것을 우리가 미리 알고 있다고 하자. 이 사실으 이용하여 문서 전체의 암호를 푸는 프로그램을 작성하라.


## 입력

첫 줄에는 양의 정수 하나만 들어 있는데, 이 정수는 입력되는 텍스트의 행 수를 나타낸다. 이후에 이 행 수만큼의 문장들이 한 행 씩 나타난다. 암호문은 소문자로만 이루어져 있으며, 스페이스는 암호화되지 않는다.

## 출력

주어진 입력이 해독가능하다면 해독된 평문을 출력한다. 가능한 암호해독 방법이 두 개 이상이라면 그 중 아무거나 하나 출력하면 된다.
해독이 불가능한 경우에는 다음 결과를 출력한다.

No Solution

## 입출력의 에

### 입력

3

vtz ud xnm xugm itr pyy jttk gmv xt otgm xt xnm puk ti xnm fprxq

xnm ceuob lrtzv ita hegfd tsmr xnm ypwq ktj

frtjrpgguvj otvxmdxd prm iev prmvx xnmq

### 출력

now is the time for all good men to come to the aid of the party

the quick brown fox jumps over the lazy dog

programming contests are fun arent they
