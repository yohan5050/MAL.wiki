Neural network 이란 무엇일까?...<br/>
인공신경망이라고 불리는 Neural network는 인간의 뇌를 모방한 것이라고 볼 수 있다. <br/>
흔히 비유하는게 뉴런과 시냅스를 얘기하는데, 뉴런은 정보를 처리하는 하나의 단위, 시냅스는 뉴런과 뉴런 간 신호를 전달하는 네트워크와 같은 것이라고 보면 되겠다. Neural network는 그렇다면 뉴런과 시냅스로 이뤄져 있는 하나의 network인데, 여기서 노드(node)라는 개념은 각각의 뉴런, 엣지(edge)는 노드와 노드를 연결하는 시냅스라고 보면 되겠다. <br/>
각 노드는 weight 와 bias 를 가지고 있는데, weight 와 bias 는 입력값의 개수만큼있다. weight 와 bias 값에 따라서 노드는 입력값의 sum of ( Weight * 입력값 + bias )을 계산하고 이 값을 activation function 에 넣음으로서 어떤 output을 얻어낸다.
![뉴런](https://deeplearning4j.org/img/perceptron_node.png) <br/>
(출처 : https://skymind.ai/kr/wiki/neuralnet-overview) <br/>
노드의 입력값에 따라서 노드의 활성화/비활성화가 결정된다. (그렇기 때문에 activation function 이라고 하는건가) <br/>

