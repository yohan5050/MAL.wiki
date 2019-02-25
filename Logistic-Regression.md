## Logistic classification 이란?
_Logistic Regression (= Logistic Classification, Binary Classification)_
- **linear regression** : H(x) = Wx + b 를 찾는 과정. 
- **logistic classification** : 입력에 대해서 0과 1인지 구별하는 과정
- 쉽게 말하면 linear regression 은 어떤 값을 찾기 위한 것이고, logistic classification 은 X 가 1인지 0인지 구별하기 위함. Logistic classification 은 binary classification 이라고 생각해도 된다. 
- gradient descent algorithm : 경사를 따라 내려가면서 최저점(cost 가 0에 가까운 지점) 
- learning rate : (alpha) 얼마나 빨리 경사를 내려갈 것인가
```
ex) facebook 에서 수백개의 timeline 중에서 어떤게 나의 관심사인지 (1) 아닌지 (0) 를 구분
신용카드에서 평소 패턴과 일치하는 패턴인지 (1) 아닌지 (0) 을 구분
ex2) 이미지를 보고 이게 악성 종양인지(1) 아닌지 (0), 주식 시장에서 살까(1) 팔까(0)
```
만약에 binary classification 을 linear regression 으로 한다면? 
```
y = pass(1) / fail(0),  x = study hour

|              o o o 
|
|  x  x  x 
-----------------------
```
→ 이 경우에는 입력(x)에 대해서 유사한 Wx + b 를 구하면, 어느정도 구분을 할 수 있다  

아래와 같은 경우는??? 
```
|              o o o        o 
|
|  x  x  x 
-------------------------------
```
문제 1) cost 를 최소화하기 위해서 합격임에도 불구하고 불합격으로 인식이 될 수 있다 
문제 2) H(x) = Wx + b (0과 1 사이의 값을 가지지 않는다. ex. W = 0.5, b = 0, x 가 5면 2.5 가 나온다. ) → 모양이 좋지 않다 (어디를 기준으로 둬야할지 모르는 느낌)

해결) W와 b를 찾는 기본 방식은 유지하되, 0과 1 사이의 값을 가지는 함수에 합성시키자 → sigmoid function, logistic function 

![](https://upload.wikimedia.org/wikipedia/commons/thumb/8/88/Logistic-curve.svg/320px-Logistic-curve.svg.png)
<br/>출처 : https://en.wikipedia.org/wiki/Sigmoid_function 
z = Wx + b , H(x) = g(z) 
함수 g 는 H(x) 를 sigmoid function 합성시킨 합성함수. 
주의, sigmoid 는 input이 x가 아니라 z가 들어간다 (Wx). 이 말은 즉, linear 와 기본 아이디어는 같은데, 이를 0과 1로 압축시키기 위해서 합성시킨 합성함수 g(z) 를 만든다. 


## Logistic classification 의 cost function

**Idea**<br/>
Linear regression 의 경우, 1차 함수에 대한 cost function 은 2차함수 꼴이된다. Logistic classification의 경우의 cost function은 어떻게 정의할 수 있을까? Logistic function H(x)는 sigmoid function 이므로 cost function 은 구불구불해진다. 따라서 gradient descent algorithm 을 적용할 수 없다. 왜냐하면 gradient descent algorithm 은 local min = global min 인 함수에서만 적용 가능하기 때문이다. 즉, 시작하는 지점에 따라서 최저점이 달라질 수 있다.  (local min != global min) 

**Solution**<br/>
새로운 cost function 을 정의를 할 필요를 느끼고 아래와 같은 함수를 정의한다. 

![](https://i.stack.imgur.com/rNl1m.png)
<br/>출처 : https://stats.stackexchange.com/questions/206959/does-the-cost-function-for-logistic-regression-use-log-base-10-or-natural-logari?noredirect=1&lq=1 

(의문점 1) 왜 log 함수를 사용할까?
(해결 1) H(x) 의 e와 상응하는 것이 log 함수 → e 가 만들어 내는 울퉁불퉁한 곡선 (local min 을 정의할 수 있는 곡선)을 평평하게 만들어 주는 역할을 한다. 

(의문점 2) 왜 y = 1 일 때와 y = 0 일 때를 구분했을까? 
(대답 2) y = 1 , 내 h(x) 가 1에 가까우면 cost 는 0에 가까운 값을 가져야 한다. 반면에 0에 가까우면 발산해야한다.

```
if y = 1
H(x) 가 1 일 때, y = 1 이면 → cost 는 0 으로 수렴한다 
H(x) 가 0일 때 y = 1이면 → cost 는 무한대로 발산한다 

if y = 0 
H(x) 가 1 일 때, y = 1 이면 → cost 는 무한대로 발산한다 
H(x) 가 0일 때 y = 1이면 → cost 는 0 으로 수렴한다 
```

아래 그림 참고
![](https://ml-cheatsheet.readthedocs.io/en/latest/_images/y1andy2_logistic_function.png)
<br/>출처 : https://ml-cheatsheet.readthedocs.io/en/latest/logistic_regression.html


이 함수를 사용하면 gradient descent algorithm 을 적용할 수 있다.
 
if condition 이 있으면 코딩할 때 복잡하기 때문에 다음과 같은 식을 쓴다.

![](https://i.stack.imgur.com/zgdnk.png)
<br/>출처 : https://stackoverflow.com/questions/47795918/logistic-regression-gradient-descent

cost function 을 구했으니 minimize cost를 하기 위해서  gradient descent algorithm을 적용 
learning rate alpha 를 주고 cost function 을 적용한다. 이 과정은 linear regression 과 같음. 
