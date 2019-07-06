# Regression 이란
regression (회귀) 은 Y값에 대해서 X 값과의 상관관계를 예측하기 위한 통계적 방법이다. 
(wiki)
```
In statistical modeling, regression analysis is 
a set of statistical processes for estimating the relationships among variables.
(중략)

More specifically, regression analysis helps one understand 
how the typical value of the dependent variable (or 'criterion variable') changes 
when any one of the independent variables is varied, while the other independent variables are held fixed.
(중략)

```
출처 : https://en.wikipedia.org/wiki/Regression_analysis <br/>
즉, Y = f(x) 를 찾기 위함인데, 실제로 딱 맞는 f(x) 를 찾을 수 없기 때문에, f(x) + e (e는 오차항 확률변수) 로 표현할 수 있다. <br/>
물리학에서는 오차항을 고려하지 않지만, 확률에서는 이러한 오차항도 고려한다는 점이 다르다. <br/>
회귀에도 여러가지 종류가 있는데, 일반적으로 많이 예를 드는 것은 '평균으로의 회귀' 라고 한다. 이 평균으로의 회귀는 프랜시스 골턴이 부모와 자식의 키에 대한 연구를 통해서 <부모와 자식의 키에는 선형적 상관관계가 있고, 그 키는 작아지거나 크거나 하는 것이 아니라 전체 키의 평균으로 회귀하려는 경향이 보인다> 고 했다. 즉, 회귀선으로 돌아가려는 성질을 가지고 있다는 것이다. (출처 : https://ko.wikipedia.org/wiki/%ED%9A%8C%EA%B7%80_%EB%B6%84%EC%84%9D) <br/>
주로 regression 을 다음과 같이 표현한다.
```
잔차가 최소가 되는 회귀선을 찾는 과정
```
하지만, 이 말은 엄밀히 말하면 다음의 전제가 있어야 한다.
```
데이터의 실측치와 모델의 예측치의 잔차가 IID (Independent and Identically Distributed) 성질을 따라야 한다.
```
내가 추정한 모델(관계식) 이 제대로 된 회귀 모델인지 확인하기 위해서는 (1) 잔차의 기댓값이 0이고, (2) 평균으로 회귀하는지 알아봐야한다. 그러기 위해서는 잔차가에서 발생한 잡음(noise)가 단순히 현실세계에서 발생한 잔차인지, 내가 예측하지 못한 어떤 원인에 의해서 발생한 것인지를 확인하기 위한 성질이 IID 이다. <br/>

1) 잔차는 정규분포를 따른다 <br/>
2) 잔차는 독립변수 X 와 자기자신과 상관관계가 없어야 한다 (잔차는 독립이어야 한다) <br/>
3) 잔차의 분산은 일정해야한다 (등분산성) <br/>

- 잔차의 정규성 <br/>
정규분포는 본래 잔차의 분포를 의미하는 것이다. 그렇기 때문에 잔차가 정규분포를 따른다는 것은 매우매우매우 당연한 이야기이고, 이를 잔차가 정규분포를 따르지 않는다는 것은 내가 예측하지 못한 어떤 잡음이 존재한다는 것이다. 
```
* 데이터의 정규성 검정
참고로 데이터의 정규성을 확인하는 방법은 다양하게 있는데
(1) 히스토그램을 그린다
(2) p-value 가 1에 가까워야한다
(3) normal quantile plot 을 그린다.
이렇게 3가지만 이 블로그에서는 소개했다. 각각에 대해서 구현해보는 것도 좋은 방법이다.
```

- 잔차의 독립성 <br/>
잔차는 (1) 자기자신 (2) 독립변수 X 와 상관관계가 없어야 한다. 상관관계를 알아보는 가장 잘 알려진 방법은 Pearson 상관계수를 구하는 것이다. 상관관계가 있다는 것은 순수한 잔차가 아니라는 의미다.

```
* 데이터의 독립성 검정
(1) Pearson 상관계수가 높은 지 확인, 낮더라도 scatter plot 을 그려서 상관관계를 확인하다. (일정한 패턴이 있을 수 있기 때문에) 
(2) 독립변수 X와의 상관관계는 없지만 자기 상관성을 가진다면 이를 모델에 반영해야하고 시계열 데이터에서 많이 사용하는 auto regression류의 모델들이 그런 자기상관성을 반영한 모델들이라고 생각할 수 있다.
```
```
* 자기 상관성 모델 (auto regression)
```
- 잔차의 등분산성 <br/>
scatter plot을 통해서 확인했을 때, 데이터가 일정하지 않고, 발산하는 형태를 가지고 있으면, 이것은 등분산성이 없다고 본다. 

출처 : https://brunch.co.kr/@gimmesilver/17