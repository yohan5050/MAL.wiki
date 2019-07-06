# Activation function 이란?
Activation function은 출력값을 결정해주는 함수로, 노드의 활성/비활성상태를 결정하는 함수이기도 하다. 복습 겸 돌이켜보면, 입력 데이터 X가 주어지면, 각각의 노드는 weight를 입력데이터에 곱해주고 각각의 값을 더한다. (sum of W*X) 그리고 이 값(사실은 bias 를 더한 값) 을 activation function 에 넣음으로서, 어떤 출력값을 얻게 되는데, activation function은 출력값의 형태(얻고자 하는 결과) 에 따라 다르다. 크게 2 종류로 구분할 수 있는데, 첫 번째는 선형 함수, 두 번째는 비선형 함수다. 

## 1. 선형 함수
선형 함수는 출력값이 선형(linear)데이터인 경우에 사용한다. 하지만, 딥러닝에서는 많이 안 쓴다는 점을 기억하자. 왜냐하면, 선형 함수를 activation 함수로 쓴다는 것은, 아무리 layer 를 많이 쌓아도 하나의 layer 를 쌓은 것과 같은 효과를 나타내기 때문이다. 

## 2. 비선형 함수
비선형 함수는 classification에 주로 사용한다. 비선형 함수는 딥러닝에서 가장 많이 사용하는 activation 함수이다. 여기서도 다양한 비선형함수들이 있는데, 기본적인 3가지만 보자.

### (1) step function
step function 은 말 그대로 계단형 function 이다. x < 0 인 x 에 대해서는 y = 0, x >= 0 인 x 에 대해서는 x = 1을 가지는 함수다. 0 과 1 두개의 값만 가지기 때문에 잘 사용되진 않는다

### (2) sigmoid function
step function 이 2개의 값만 가진다면, sigmoid function 은 0과 1사이의 값을 가진다. sigmoid function 은 과거에 activation function 으로 많이 사용되었으나, 근래들어서는 머신러닝 모델의 layer 가 증가함에 따라서 Vanishing Gradient 때문에 많이 사용되진 않는다. 

### (3) ReLU (Rectified Linear Unit)
sigmoid function이 Vanishing Gradient 문제를 가지고 있었기 때문에, 이를 해결하기 위해서 x < 0에 대해서는 0의 값을 가지고, x >= 0 에 대해서는 x 값을 가진다. 이 ReLU 함수가 대표적으로 사용되는 activation function 이다. 


