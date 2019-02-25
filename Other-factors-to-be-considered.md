## 1. Learning rate
**overshooting** : alpha 값이 매우 크다 → min 값을 찾지 못한다 <br/>
**small learning rate** : step 을 설정하는데 local min 에서 stop 해버린다. 
어떻게 정할 것인가? 경험 기반에 의해서 

## 2. Preprocessing for gradient descent
: gradient descent 를 접목할 때, 값의 차이가 있을 때 normalize 가 필요할 때있다 (zero centered data, normalized data). 등고선의 모양이 길쭉하게 있는게 아니라 원 모양을 띄도록 해야한다. (성능을 높이는 방법 중 하나. standardization →  x’j = xj - mean / var j )

## 3. Overfitting : 학습데이터가 모델에 너무 딱 맞음 →  주어진 데이터에만 맞고, 일반적으로 적용할 수 없다. 

해결 방법
- training data set 을 많이 한다.
- feature 의 개수를 줄인다.
- regularization 을 한다

**Regularization** : 구부리지말고 펴!
cost 함수에 e term 을 적용 : 각각 element 를 제곱하고 그 값을 합한다.
<br/>왜? w 가 커서 구불해지는 것이므로, w 를 cost function 에 추가해서 cost 를 작게하는 w 를 찾도록 만든다 

![](https://letslearnai.com/img/posts/l2-regularization.png)
<br/>출처 : https://letslearnai.com/2018/03/10/what-is-regularization-in-machine-learning.html 

_* 여기서 p 는  regularization strength 으로 0으로 두면 regularization 을 하지 않겠다는 것을 의미_

![](https://upload.wikimedia.org/wikipedia/commons/thumb/1/19/Overfitting.svg/300px-Overfitting.svg.png)
<br/>출처 : https://en.wikipedia.org/wiki/Overfitting 


## 4. Evaluation
앞부분 데이터 30% : training data set (모델을 만든다), test data set 70% (단 한 번의 기회로 model 에 적용시킨다). 반드시 구분짓는다

training / validation / testing 
validation : 튜닝하는 값 (alpha learning rate, gamma regularization strength)


![](https://cdn-images-1.medium.com/max/800/1*Nv2NNALuokZEcV6hYEHdGA.png)
출처 : https://towardsdatascience.com/train-validation-and-test-sets-72cb40cba9e7 

- offline learning : 데이터 셋을 한 번에 넣어서 학습 
- online learning : 데이터 셋을 나눠서 여러 번에 걸친다 
```
0~10만 → 모델 A
10만 ~ 20만 → 모델 A + a
```
accuracy 를 측정한다