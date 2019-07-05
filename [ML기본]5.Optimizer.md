# Optimizer
cost function 을 최소로 수렴하기 위한 방법이다. 대표적으로 Gradient Descent Optimizer, Adam optimizer, Cross entropy optimizer가 있다. 

# Gradient Descent Optimizer
결국 오차를 줄이기 위해서 계수를 보정해나가는 방향으로 인공신경망을 업데이트하는 것이 학습의 과정이다. 어떻게 하면 오차를 줄이는 방향으로 업데이트를 할 수 있을까 생각해보면, 오차를 줄이는 방향으로 증가/감소시킬 수 있는 값 a를 구해야하는 것인데 이 값은 오차와 계수의 편미분으로 구할 수 있다 