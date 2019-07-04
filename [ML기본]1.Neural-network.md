# Neural network 이란 무엇일까?...
인공신경망이라고 불리는 Neural network는 인간의 뇌를 모방한 것이라고 볼 수 있다. <br/>
흔히 비유하는게 뉴런과 시냅스를 얘기하는데, 뉴런은 정보를 처리하는 하나의 단위, 시냅스는 뉴런과 뉴런 간 신호를 전달하는 네트워크와 같은 것이라고 보면 되겠다. Neural network는 그렇다면 뉴런과 시냅스로 이뤄져 있는 하나의 network인데, 여기서 노드(node)라는 개념은 각각의 뉴런, 엣지(edge)는 노드와 노드를 연결하는 시냅스라고 보면 되겠다. <br/>
각 노드는 weight 와 bias 를 가지고 있는데, weight 와 bias 는 입력값의 개수만큼있다. weight 와 bias 값에 따라서 노드는 입력값의 sum of ( Weight * 입력값 + bias )을 계산하고 이 값을 activation function 에 넣음으로서 어떤 output을 얻어낸다.
![뉴런](https://deeplearning4j.org/img/perceptron_node.png) <br/>
(출처 : https://skymind.ai/kr/wiki/neuralnet-overview) <br/>
노드의 입력값에 따라서 노드의 활성화/비활성화가 결정된다. (그렇기 때문에 activation function 이라고 하는건가) <br/>
이렇게 입력값은 출력값을 만들고, 이 출력값은 다시 다른 층(layer)의 입력값이 된다. 이 과정을 여러 번 반복하게 되면서 weight 와 bias 값이 업데이트하게 되는데, 이를 training 이라고 한다. 이러한 층이 여러 개(일반적으로 2개 이상)가 있으면 Deep network (심층 신경망)을 구성하게 되는 것이다. 각각의 노드는 다른 특징을 추출하게 되고, 각각의 층은 다른 층위(level)에서의 특징을 학습하게 된다. 즉, 노드는 사람의 눈,코,입 등에 대한 특징을 알아내는 역할은 한다면, 얕은(shallow) 층위의 layer에서는 눈의 단순하고 구체적인 윤곽에 대해서 판단을 하고, 더 깊은(deep) 층위의 신경망에서는 좀 더 고차원의 특징(복잡하고 추상적인 윤곽)에 대해서 학습을 한다. <br/>

# 기계학습과 심층 인공신경망은 다르다? 
기존이 기계학습과 다른 점은 심층 인공신경망은 Feature extraction 을 자동으로 해준다. " CNN 이 알아서 feature 를 찾아준다 " 라는 얘기를 들었을 때 믿지 않았지만, 실제로 그렇게 작동한다. 데이터만 입력값으로 넣으면, 자동으로 feature 를 찾아서 이후 데이터에 대한 prediction 을 하게 된다. <br/>
출력층에서 가지는 대부분의 함수는 softmax 또는 logistic인 경우가 대부분이다. 출력은 대부분 category에 대한 확률로 나온다. 

# 학습과정
학습하는 과정은 다음과 같다. 아래 과정을 수렴하기 충분한 횟수만큼 반복한다. 
```
1. 계수 * 입력값 = 예측값
2. 예측값 - 실제값 = 오차
3. 오차 * 계수별 오차기여도 = 업데이트 된 계수 값
4. activation function 을 통해서 출력값으로 나온다 
* 일반적으로 activation function 은 비선형함수(non-linear function)을 사용한다. 그 이유는 노드의 출력값이 크게 발산하는 것을 방지하기 위함이다. 대표적으로 sigmoid, hyper tansension function, ReLU function 이 있다. 
```
# Backpropagation (역전파) 
