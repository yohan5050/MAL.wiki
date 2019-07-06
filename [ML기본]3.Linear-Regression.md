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

Coursera Week 2. Machine Learning by Andrew Ng

# Linear Regression with multiple variables

## 1. Multiple Features

 ![](https://user-images.githubusercontent.com/26243651/49571816-a0df0a00-f97d-11e8-94f4-bde413254670.png)

집 값을 결정하기 위한 feature가 여러 개인 경우의 Linear Regression을 알아보기 전에
먼저 표기법에 대해서 알아보면,

* m = training example의 개수, 즉 위의 표에서 행(row)의 개수
* n  = feature의 개수, 위의 표에서는 4개(1 ~ 4)
* x (i)는 i번째 training example, 즉 i번째 행(row)의 feature 값들 전부를 뜻한다.
* x j (i)는 i번째 training example에서 j번째 feature값을 뜻한다.

### test

 ![](https://user-images.githubusercontent.com/26243651/49572016-29f64100-f97e-11e8-8294-f42a3ce15617.png)

<정답> x 1 (4) 는 4번째 행에 있는 4번째 training example의 1번째 feature(Size)를 뜻한다.

* Hypothesis   
![](https://user-images.githubusercontent.com/26243651/49572332-e5b77080-f97e-11e8-86a0-b4cf952c6e50.png)


    feature가 1개일 때 : ht(x) = t0 + t1 x (x is single feature)
    feature가 여러 개일 때 : ht(x) = t0 + t1x1 + t2x2 + t3x3 + ... + tnxn -> 각 feature별로 theta(가중치)값이 다르다(t0, t1, ...tn)

 ![](https://user-images.githubusercontent.com/26243651/49572387-02ec3f00-f97f-11e8-8751-65fbf422ba05.png)

행렬 계산의 편의를 위해서 x0 = 1을 추가한다. x0를 추가하게 되면 ht(x)식을 transpose(t) * X의 행렬계산으로 표현 및 계산할 수 있다.

***
## 2. Gradient Descent for Multiple Variables
* Feature가 여러 개 있을 때 gradient descent를 어떻게 적용할까?
 
![](https://user-images.githubusercontent.com/26243651/49572428-1d261d00-f97f-11e8-9341-b574d18514a8.png)

feature가 1개일 때 theta0, theta1을 simultaneously update해준 것처럼 feature가 여러 개인 경우에도 t0(theta0)부터 tn(theta n)까지 J(theta)를 미분한 값 * alpha(learning rrate)를 빼면서 simultaneously update해주면 된다.

 ![](https://user-images.githubusercontent.com/26243651/49572454-3038ed00-f97f-11e8-902e-64954c4eceff.png)

x0가 1이기 때문에 feature가 여러 개일 때의 gradient descent와 사실 feature가 1개일 때와 방식은 똑같다.

***
## 3. Feature Scaling
 
![image](https://user-images.githubusercontent.com/26243651/49572504-4f377f00-f97f-11e8-8db5-bcbc427a7916.png)

여러 개의 feature가 있을 때, 각 feature들의 범위가 서로 비슷하지 않고 왼쪽 그림처럼 (0-2000, 1-5) 차이가 크게 난다면 gradient descent 시
왼쪽 그림처럼 등고선 그래프가 균형이 안 맞는 얇고 긴 모양으로 그려지게 되고, 최소값을 찾는데 더 오래 걸리게 된다.
이 때, 유용한 방법이 feature를 조절(scale)하는 feature scaling이다. 

feature scaling은 각 feature들의 범위를 비슷하게 만드는 것으로, 오른쪽 그림에서 볼 수 있듯이 범위가 0-2000인 feature는 2000으로 나눠주고,
범위가 1-5인 feature는 5로 나눠서 두 feature의 범위를 0-1로 조절(scale)했다. 
그 결과로, 오른쪽의 등고선 그래프에서 볼 수 있듯이, 훨씬 더 원에 가까운 등고선 그래프가 그려지게 되고 gradient descent시 더 정확한 방향으로 이동하여 최소값을 더 빠르게 찾을 수 있다.

보통은 feature의 범위가 -1 이상 1이하가 되도록 한다. 그렇다고 정확하게 -1이상 1이하에 범위가 형성되어야 하는 것은 아니다. -3 - 3 정도, -1/3 - 1/3 정도도 괜찮다. 어느정도 비슷하면 괜찮다.
하지만 -100 - 100, -0.0001 - 0.0001 이런 것들은 -1 - 1과 비교했을 때 차이가 크기때문에 feature scaling이 필요하다. 

![image](https://user-images.githubusercontent.com/26243651/49572554-6d9d7a80-f97f-11e8-83cb-ea86f70c864e.png)

mean normalization
각 feature의 평균을 0에 가깝게 만드는 feature scaling방법이다. 
앞서 살펴본 feature scaling방법에서 x를 x - avg(평균) 로 대체하면 된다. 
즉, x = (x - avg) / (max - min) 이 되고, 대략적으로 -0.5 <= x <= 0.5정도(평균 값에 따라 이 범위를 벗어날 수도 있지만 대략적으로 비슷)의 범위를 갖게되며, 평균은 0에 가까워진다.
(x-avg)값을 (max - min)값으로 나눠도 되고, 표준편차(standard deviation, Root(분산)) 값으로 나눠도 된다고 한다.

참고) 분산, 표준편차( = Root(분산))

![image](https://user-images.githubusercontent.com/26243651/49572639-90c82a00-f97f-11e8-9d82-6f0833b883a8.png)

결론: feature scaling을 적용하면 gradient descent는 적은 수의 반복으로도 최소값에 수렴하고 더 빨라진다.
 
***
## 4. Learning Rate
* gradient descent가 잘 동작하고 있는지 어떻게 확인(debugging)할 것인가?

1. 먼저 gradient descent를 반복횟수 증가에  따라 변하는 J(theta)값에 대한 그래프를 그려본다. 
2. 만약 gradient descent가 잘 동작하고 있다면, J(theta)값은 매 반복마다 감소해야 한다.
3. 또한 그래프를 통해 J(theta)값이 수렴하는지 아닌지를 볼 수 있다.
 
![image](https://user-images.githubusercontent.com/26243651/49572685-a3dafa00-f97f-11e8-8d8d-1d07f2d49ced.png)

이 그래프에서는 대략 400번의 gradient descent 반복 이후에 수렴한다는 것을 알 수 있다.

참고)  automatic convergence test: 그래프를 보지 않고도, gradient descent가 수렴하는지 알려주는 알고리즘
automatic convergence test의 예 - 반복 한번(one iteration) 당 J(theta)의 감소량이 특정값(e.g. 0.001)보다 작을 때 수렴한다고 판단
하지만 특정값(threshold)를 결정하는 것이 어려운 일이기 때문에 gradient descent가 수렴하는가를 확인하기 위해서 그래프를 그리는 것이 낫다.

* learning rate인 alpha값은 어떻게 정할 것인가?

  이것 역시 반복횟수 증가에 따른 J(theta)값의 그래프를 보고 판단할 수 있다.
    
![image](https://user-images.githubusercontent.com/26243651/49572737-c10fc880-f97f-11e8-9827-2de9b253dc65.png)
![image](https://user-images.githubusercontent.com/26243651/49572755-cbca5d80-f97f-11e8-9b68-43d13db0b2d3.png)

첫번째 그래프를 보면, 반복횟수 증가에 따라 J(theta)값이 계속 증가하는데, 이 경우는 두번째 그래프에서 볼 수 있듯이 alpha값이 너무 커서 
Gradient descent마다 최소값에 접근하지 못하고 J(theta)값이 커지는 것으로 볼 수 있다. 그래서 이런 경우에는 alpha값을 줄여야 한다.

![image](https://user-images.githubusercontent.com/26243651/49573474-66776c00-f981-11e8-966b-c6461262c89d.png)

위의 그래프에서 보듯이, 반복횟수 증가에 따라 J(theta)값이 어딘가로 수렴하지 못하고 증가했다 줄어들었다 하는 경우 역시 alpha값이 너무 커서 그렇다고 볼 수 있다.
이 경우에도 alpha값을 줄여야 한다.

실제로 linear regression에서 learning rate alpha값이 적절히 작을 경우 J(theta)값은 매 반복마다 감소한다는 사실이 알려져 있다. 
그러므로 J(theta)값이 감소하지 않는다면 alpha값이 크다는 것을 알 수 있고, alpha값을 줄여야 한다.
하지만 alpha값이 너무 작아서 gradient descent가 너무 천천히 수렴하는 것도 피해야 한다. 

### test
 
![image](https://user-images.githubusercontent.com/26243651/49573511-7a22d280-f981-11e8-9bf4-60b7f9e51c4b.png)

* alpha값이 너무 작으면 너무 천천히 수렴하게되고, 너무 크면 매 반복마다 감소하지 않고, 수렴하지 않게 될 수 있다(참고로 alpha값이 너무 큰 경우에도 천천히 수렴하는 문제가 발생할 수 있다고 함).
* 그렇다면 적절한 learning rate(alpha)값은 어떻게 정하는 것이 좋을까?

1. 먼저 alpha를 아주 작은 값(e.g. 0.001)으로 설정하고 gradient descent를 시작한다. 
2. iteration - J(theta)그래프를 그려서 gradient descent의 동작을 확인하고, J(theta)값이 빠르게 감소할 때까지 alpha값을 3배정도 씩(..., 0.001, 0.003, 0.01, 0.03, 0.1, 0.3, 1, ...) 늘려나간다.
3. 그렇게해서 가능한 가장 큰 값을 찾고 가장 큰 값에서 조금 작은 값을 선택하면 적절한 learning rate를 얻을 수 있다.

***
## 5. Features and Polynomial Regression
집 값을 예측하기 위한 feature로 집의 가로길이(frontage)와 세로길이(depth)가 있다고 하자.

![](https://user-images.githubusercontent.com/26243651/49573529-89a21b80-f981-11e8-9496-3c69bbd70e96.png)

이 경우, 단순히 주어진 두개의 feature를 사용해 hypothesis를 만들 수도 있지만,
"집의 면적 = 집의 가로길이 * 집의 세로길이" 이용해서 집의 면적이라는 새로운 feature와 hypothesis를 만들 수 있다.

![](https://user-images.githubusercontent.com/26243651/49573557-9a529180-f981-11e8-889b-c11dceab29f3.png)

즉, 주어진 문제와 feature의 특성을 이해하고, 그에 맞는 새로운 feature를 이용해 더 나은 모델을 만들 수 있다. 

* polynomial regression - feature를 선택하는 것과 밀접하게 관련이 있다.
 
![image](https://user-images.githubusercontent.com/26243651/49574259-519bd800-f983-11e8-9132-c63eb80e6863.png)

위의 그래프에서 분포된 데이터는 직선으로 표현할 수 없다. 이차함수 모델(hypothesis)을 이용하면 주어진 데이터는 적절히 표현할 수 있지만,
이차함수는 포물선을 그리며 감소하는 형태를 보이는데, 집의 크기가 커짐에 따라 집 값이 줄어들리가 없기 때문에 이차함수도 역시 적절하지 않다.
삼차함수를 이용하면 주어진 데이터를 잘 표현할 수 있다.

* 그렇다면 어떻게 이 삼차함수를 이용한 모델을 만들 수 있을까?

  multivariant linear regression의 구조를 이용하여 만들 수 있다.
 
![image](https://user-images.githubusercontent.com/26243651/49574314-7b54ff00-f983-11e8-9ec2-41151eb6b33d.png)

위의 그림과 같이 기존의 multivariant linear regression hypothesis식의 feature x1, x2, x3에 각각 size, size^2, size^3을 대입하면
삼차함수를 이용한 모델을 이용해 linear regression을 수행할 수 있다.
주의할 점은, 이런 경우 size^2, size^3에 해당하는 feature들의 범위가 매우 커질 수 있으므로 feature scaling을 꼭 해줘야 한다.

추가 예시)
 
![image](https://user-images.githubusercontent.com/26243651/49574329-87d95780-f983-11e8-85d1-1d591876396c.png)

앞서 본 것과 같은 그래프인데, 앞에서는 삼차함수를 모델로 선택했지만, 문제를 다른 관점에서 본다면 루트함수를 사용하는 것이 더 좋은 모델일 수 있다.

### test

![image](https://user-images.githubusercontent.com/26243651/49574353-9b84be00-f983-11e8-867e-b96ce4c8116f.png)
  
<정답> 두 개의 feature(x1, x2) 각각의 범위가 서로 비슷하지 않아서 feature scaling이 필요하다.
size의 범위가 1000정도 이므로, 1000으로 x1(size)를 나눠서 feature scaling을 할 수 있는데, x2의 경우 Root(size)이므로 Root(1000)으로 나눠주면  두 featrue가 비슷한 범위를 가지게 된다.

***
## 6. Normal Equation
gradient descent는 최적의 theta값을 구하기 위해 여러번의 반복이 필요한 반면에, normal equation을 이용하면 한 번에 최적의 theta값을 구할 수 있다.

![image](https://user-images.githubusercontent.com/26243651/49574391-adfef780-f983-11e8-9a14-f4e512ec28d4.png)
 
feature가 1개일 때는 J(theta)가 이차함수 형태가 되므로 미분하여 미분값이 0이되는 theta값을 찾으면 된다.

![image](https://user-images.githubusercontent.com/26243651/49574423-c111c780-f983-11e8-8a4b-09d780e8ef1d.png)

feature가 여러 개일 때는 각 theta에 대해서 차례대로 편미분하여 그 값이 모두 0이되게 theta값을 구하면 된다.
하지만 이렇게 하면 시간이 오래걸린다.

Normal Equation공식을 사용하면 한 번에 theta값을 구할 수 있다. 또한 각 feature의 밤위가 다르고 차이가 커도, feature scaling을 할 필요가 없다.

<Normal Equation Formula>

![image](https://user-images.githubusercontent.com/26243651/49574455-d129a700-f983-11e8-82e2-94d5331978c7.png)

** theta = inverse(transpose(X) * X) * transpose(X) * y **

<행렬 계산 예시>
 
![image](https://user-images.githubusercontent.com/26243651/49574712-5d3bce80-f984-11e8-97dd-a8ae1f84623e.png)

feature 행렬에 모두 1로 구성된 x0열을 추가해서 X를 만들고, Normal Equation 공식을 이용하면 theta값을 구할 수 있다.

### test
 
![image](https://user-images.githubusercontent.com/26243651/49574758-70e73500-f984-11e8-9f0c-9064d7c45411.png)

<정답>

![image](https://user-images.githubusercontent.com/26243651/49574778-7b093380-f984-11e8-830c-dff9f4ea76be.png)

* Gradient Descent vs. Normal Equation

| Column 1 | Gradient Descent | Normal Equation |
| -------- | -------- | -------- |
| learning rate    | learning rate(alpha)를 찾아야 한다.    | learning rate를 정할 필요가 없어 편리하고 구현이 간단하다.    |
| iteration    | 많은 반복(iteration)이 필요하다.   | 반복(iteration) 및 수렴을 확인하는 작업이 없다.   |
| the number of features (n)   | feature가 많을 때(n이 클 때) 효과적이다.   | 계산이 필요하다. feature의 개수가 n개일 때, O(n ^ 3)의 시간이 걸린다. 즉 n이 커지면 매우 느려진다.  |
|  |  |  |

feature의 개수가 많을 때는 gradient descent를, feature의 개수가 적을 때는 normal equation을 사용하는 게 좋다.
feature의 개수가 대략 10,000개부터 normal equation이 느려지기 시작한다.

구체적으로 feature의 개수가 1,000개 이하인 경우 normal equation을 사용하는 것이 좋다.
그리고 feature의 개수가 매우 큰 경우에는 gradient descent를 강력 추천한다. - by Andrew Ng

참고로 분류(classification ) 알고리즘 중에서도 logistic regression 알고리즘 같은 정교한 학습 알고리즘에 normal equation은 적합하지 않고, 
gradient descent가 적합하다.

***
## 7. Normal Equation Noninvertibility
* normal equation을 사용하려고 하는데 역행렬이 존재하지 않는 경우에는 어떻게 할까?
 
![image](https://user-images.githubusercontent.com/26243651/49574959-e5ba6f00-f984-11e8-8d4d-039818ed758e.png)

사실 X'X의 역행렬이 존재하지 않는 경우는 거의 없다. 하지만 설령 역행렬이 존재하지 않더라도 Octave에서 pinv함수를 사용하면 올바른 theta값을 구할 수 있다고 한다. 

참고) pinv, inv 함수
pinv: pseudo-inverse
inv: inverse

* 그렇다면 X'X의 역행렬이 없는 경우는 어떤 경우일까? 

1. Redundant features (linearly dependent)  
불필요한 feature가 있는 경우 - 예를 들어, 집값을 예측하는데 feature로 feet제곱 단위의 size와 meter제곱 단위의 size인 feature가 있다고 하면, 
두 feature는 단위만 다르고 서로 의미하는 게 같은 feature이고 feature1 = b * feature2 와 같이 나타낼 수 있다(linearly dependent). 그래서 이런 경우에는
역행렬이 없다는 것이 증명된다고 한다.
그러므로 feature를 보고 위와 같이 불필요한 feature가 있으면 그 중 하나를 지우면 된다.

2. Too many features (e.g. m <= n)        
너무 많은 feature를 가지고 학습 알고리즘을 사용하는 경우 - 예를 들면, feature의 개수 n이 training example 의 개수 m과 같거나 클 때가 있다. 
training example이 10개인데, feature의 개수는 100개라면 가끔은 잘 돌아갈 수 있지만 별로 좋지 않은 경우라고 볼 수 있다.
10개의 training example로 100개 정도의 파라미터를 표현하기에는 data가 충분하지 않기 때문이다. 
그래서 이 경우에는 feature를 삭제해서 feature의 개수를 줄이거나 regularization(적은 training set으로 많은 feature 파라미터를 표현하는 것을 가능하게 하는 기술 _ 강의 후반부에 배울 것임)을 사용한다. 
    
결론: 일단, feature중에 불필요한 것이 있는지 확인해서 불필요한 feature가 없을 때까지 지운다. 그리고 feature의 개수가 너무 많지 않은지 확인한다. feature가 너무 많다면 없어도 상관없는 feature를 지우거나 regularization을 사용할지 고민한다.  (참고로, feature가 너무 많은 경우 왜 문제가 되는지와 regularization에 대해서는 강의 후반부에 배울 것이다.)
또한 사실 역행렬이 없는 경우가 거의 발생하지 않고, 만약 octave를 사용한다면 pinv를, 다른 선형대수학 라이브러리를 사용한다면 pseudo-inverse라 불리는 것을 사용하면 되기때문에 구현상 큰 문제가 될리는 없다.

***
## Octave Tutorial
(추후 시간되면 정리)
