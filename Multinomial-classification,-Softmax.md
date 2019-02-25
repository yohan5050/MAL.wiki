## multinomial classification

**Intro**
Logistic classification 은 binary classification 이었는데, 여러 개의 카테고리(또는 클래스)로 분류하고 싶은 경우에는? 

**Multinomial classification 이란?**
```
x → [  ] → [ s ] → Y (0 or 1)
     W       z   
_* s 는 sigmoid function _
```
여기서 W 를 알아낸다(학습시킨다)는 hyper plane 을 찾는다라는 말과 같다. 즉, multinomial classification 은 A, B, C 를 구분할 수 있는 3개의 hyper plane 을 찾는다라는 말과 같다. 
![](https://i.stack.imgur.com/La40O.jpg)
출처 : https://stats.stackexchange.com/questions/272934/binary-and-multiclass-classifiers 

<br/>A, B, C 를 구분하기 위해서는? 
```
W → [  A?  ] → Y : A 를 구분할 수 있는 W, b  
W → [  B?  ] → Y : B 를 구분할 수 있는 W, b
W → [  C?  ] → Y : C 를 구분할 수 있는 W, b
```

여기서 w 개수와 x 개수는 입력의 변수가 되는 종류의 개수 (multi variable)이고, 우리가 원하는 카테고리의 개수와는 무관하다.
```
[ w1, w2, w3, w4]   [  x1 ]   
	            [  x2 ]
	            [  x3 ]
	            [  x4 ]
```
아래와 같이 카테고리의 개수만큼 같은 작업을 반복한다. 
```
[ wA1, wA2, wA3, wA4]   [  x1 ]   
	                [  x2 ]
    	                [  x3 ]
	                [  x4 ]

[ wB1, wB2, wB3, wB4]   [  x1 ]   
	                [  x2 ]
    	                [  x3 ]
	                [  x4 ]

[ wC1, wC2, wC3, wC4]   [  x1 ]      
	                [  x2 ]
    	                [  x3 ]
	                [  x4 ]
```
이처럼 하나의 matrix 로 만들 수 있다. 

## Softmax 

위의 결과는 하나의 벡터로 나올 것
_* 벡터는 Nx1 형태로 나온다. 즉, 세로 모양이다.  matrix multiplication 을 위해서 W^T (전치행렬, transpose) 를 했던 것 _
_이 결과에 softmax 를 적용 (sigmoid function 이랑 관련 없다. sigmoid 는 binary classification 을 사용할 때 쓴 것)_

```
궁금한 점 : softmax 로 binary classification 해도 무리가 없겠지? 
```

(1) **softmax** : 벡터로 나온 값을 0과 1 사이의 값으로 바꿔주는 역할을 한다. 합은 1이고, 각각은 확률을 의미한다. 
(2) **one-hot encoding** : softmax 에서 하나를 선택하는 것 (ex. argmax) 
(3) **cost function** 

**Cross entropy**
```
L = [0]  
    [1]  = B 다 
Y = [0]
    [1]  =  B  다 → 예측 성공
Y = [1]  = A 다 → 예측 실패 
    [0] 
```

위에 L 은 B 를 구별하기 위한 것으로 A 를 구별하기 위해서는 L  = [1] \n [0] 을 만들면 된다. 
<br/>결국 A와 B를 구별하기 위한 Li 가 필요한 것이고, 여기에 element multiplication -log(Si) 를 곱한다

**→ D(S, L) = - sigma(Li * log(Si))**

logistic classification 하고 차이가 없다 (똑같다!왜?)
