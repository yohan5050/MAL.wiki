# Optimizer
cost function 을 최소로 수렴하기 위한 방법이다. 대표적으로 Gradient Descent Optimizer, Adam optimizer, Cross entropy optimizer가 있다. 

##  1. Gradient Descent Optimizer
결국 오차를 줄이기 위해서 계수를 보정해나가는 방향으로 인공신경망을 업데이트하는 것이 학습의 과정이다. 어떻게 하면 오차를 줄이는 방향으로 업데이트를 할 수 있을까 생각해보면, 오차를 줄이는 방향으로 증가/감소시킬 수 있는 값 a를 구해야하는 것인데 이 값은 오차와 계수의 편미분으로 구할 수 있다.
![](https://cdn-images-1.medium.com/max/1600/1*jNyE54fTVOH1203IwYeNEg.png) <br/>
출처 : https://towardsdatascience.com/gradient-descent-algorithm-and-its-variants-10f652806a3 <br/>
위 그림에서 x 축은 W 값, 그리고 y 축은 J(W) 값이다. 여기서 J(W) 는  W값에 따른 cost function 이고, 이 Mean Square Error 를 사용하면 항상 최소값을 가지는 cost function 형태를 가진다. 특정 W에서 미분한 값을 alpha (learning rate, 0 ~ 1)를 곱해서 W 값에 빼서 업데이트 해준다면, W 는 최소값을 향해서 수렴하게 될 것이다. 

## 2. Adam Optimizer 
Adam optimizer 는 최근에 가장 대표적으로 사용되는 optimizer 이다. 

![협곡_optimizer](https://t1.daumcdn.net/cfile/tistory/996A04425AB85ED026)
![말안장_optimizer](https://t1.daumcdn.net/cfile/tistory/99EF38455AB85F5B22)
출처 : https://gomguard.tistory.com/187 <br/>
이 블로그, 너무 잘 정리해놓은 것 같은데