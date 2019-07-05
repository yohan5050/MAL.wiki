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
회귀에도 여러가지 종류가 있는데, 일반적으로 많이 예를 드는 것은 '평균으로의 회귀' 라고 한다. 이 평균으로의 회귀는 프랜시스 골턴이 부모와 자식의 키에 대한 연구를 통해서 <부모와 자식의 키에는 선형적 상관관계가 있고, 그 키는 작아지거나 크거나 하는 것이 아니라 전체 키의 평균으로 회귀하려는 경향이 보인다> 고 했다. 즉, 회귀선으로 돌어가려는 성질을 가지고 있다는 것이다. (출처 : https://ko.wikipedia.org/wiki/%ED%9A%8C%EA%B7%80_%EB%B6%84%EC%84%9D) <br/>

출처 : https://brunch.co.kr/@gimmesilver/17