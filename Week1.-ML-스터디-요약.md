Coursera Week1. Machine Learning by Andrew Ng

1. ML 의 종류
    1) Supervised Learning : x는 y 다 라고 정의를 한 후, 학습을 시켜서 새로운 데이터 a 에 대해서 b 다 라고 말할 수 있도록 한다. 
    2) Unsupervised Learning : x는 y다 라고 정의할 수 없고, 비슷한 속성을 가진 것들끼리 묶어서 카테고리별로 분류하고, 새로운 데이터 a 에 대해서 A 카테고리다 라고 말할 수 있도록 한다. 

2. Supervised Learning
    1) Classification problem (ex. Logistic classification) : 이산적인 Y = {Y1, Y2, ... YN}에 대해서 어떤 데이터 X 가 들어왔을 때, Yk 다 라고 구분할 수 있어야 하는 문제. (예를 들어, 혈압 데이터와 식습관 데이터를 제공하고 고혈압 환자이다(1) 아니다(0)를 구분)
    2) Regression problem (ex. Linear Regression) : training data { {X1, Y2}, {X2, Y2}, ... {Xn, Yn}} 에 대해서 이 training data 를 대표할 수 있는 f(x) 를 구하고, 새로운 데이터 a 에 대해서 f(a)를 구해야 하는 문제 (예를 들어, 10년간의 연봉 데이터를 통해서 올해의 연봉을 예측) 

3. Unsupervised Learning 
    1) Cocktail Party Problem : 매우 소란스러운 파티에서 A가 전화로 무언가를 말하려고 한다. 이 때, 소란스러운 배경음악 때문에 상대방이 A가 말하는 것을 잘 듣지 못할 수 있다. 이런 경우에 unsupervised learning을 통해서 두 소리를 구분할 수 있다
    2) Clustering : Unsupervised Learning 은 clustering 기법을 사용한다. 가장 근접한 데이터끼리는 더 근접하게 만들고, 다른 그룹과는 차이를 많이 두는 것이다. 

4. Regression : Linear regression
    과정
    1) H(x) 를 가정한다
    2) H(x) 에 대한 Cost function 을 구한다
    3) Cost function을 최소화시키는 방향으로 업데이트한다.

```
hypothesis -> parameter -> cost function -> goal

Hypothesis : H(x) = Wx + b
Parameter : W, b
Cost function : J(W, b) = 1/(2*m) * sum from 1 to m (H(x) - y)^2, when m is number of training data
Minimize cost function to 0
```

5. Gradient Descent Algorithm : cost function 뿐만 아니라 어떤 function 에도 적용할 수 있다.
    * 특징 : local minimum 을 찾을 수 있다.
    * 단점 : 시작 위치에 따라서 global minimum 을 찾을 수 없다.
    * Linear Regression 에서는 Cost funciton 이 Convex 형태를 띠기 때문에 여러 개의 minimum 값을 가질 수 없다. 즉, gradient descent algorithm 을 사용하면, 항상 최소로 수렴할 수 있다는 뜻이다


_* Linear regression에서는 Gradient Descent Algorithm 이 항상 최소로 수렴한다_
![](https://cdn-images-1.medium.com/max/1600/0*X09H19Ylqmw_Yjw9.png)

출처 : https://hackernoon.com/dl03-gradient-descent-719aff91c7d6 
 
Gradient Descent Algorithm 작동 방식
```
1. W` = W - å*(d/dW J(W)), 즉, 기존의 W값에 W에 대한 cost function J 를 미분한 값을 뺀다
여기서 å는 learning rate 이다. 쉽게 말하며 min 값을 향해서 이동할 건데, 얼만큼 이동할 것인지를 의미한다.
W` 뿐만 아니라 b`에 대해서도 똑같은 작업을 해준다.
2. W` 이 0만큼 충분히 작아질 때까지 반복한다
- 이를 '반복최소이승법' 이라고 부른다.


```
_* Gradient Descent Algorithm 작동 방식_
![](https://cdn-images-1.medium.com/max/800/0*rBQI7uBhBKE8KT-X.png)

출처 : https://hackernoon.com/gradient-descent-aynk-7cbe95a778da

```
왜 미분한 값을 빼줄까?
J(W, b) 가 0인 지점을 기준으로 오른쪽은 기울기가 양수, 왼쪽은 기울기가 음수로 표현됨. 그래서 이 값을 빼는 것은 J(W, b) 가 0인 곳으로 수렴하는 효과를 가짐.
```
6. 기타 내용
Batch : training data를 통해서 최소의 cost function 값을 가지는 H(x) 를 알아냈다. 이 때, 우리가 모든 training data 를 모두 사용했으므로 이를 Batch 라고 부른다. 

Simultaneous update: W 와 b 를 업데이트 시켜줄 때, W와 b는 동시에 업데이트 되어야 한다. 동시에 업데이트 한다는 말은 아래 코드와 같다
```
tmp1 := get_GD(W, b);
tmp2 := get_GD(W, b);
W := tmp1;
b := tmp2;

/*
W := get_GD(W, b);
b := get_GD(W, b);
위와 같이 하면 update 된 W 가 다음 줄에 영향을 준다.
*/
```


이 그래프가 의미하는 것 : W, b, J(W,b)에 대한 3차원 그래프이고, Linear Regression 에서는 아래쪽 그래프의 형태를 띠게 된다.

![](https://cdn-images-1.medium.com/max/800/1*f9a162GhpMbiTVTAua_lLQ.png)
![](https://cdn-images-1.medium.com/max/1600/0*X09H19Ylqmw_Yjw9.png)

 * 출처 : https://hackernoon.com/gradient-descent-aynk-7cbe95a778da 

