# Cartpole Tutorial
## main.py
```python
import numpy as np
from collections import deque
import dqn
import random
import gym
import matplotlib.pyplot as plt

env = gym.make('CartPole-v0')
# set max episode step in the game
env._max_episode_steps = 500
INPUT_SIZE = env.observation_space.shape[0]
OUTPUT_SIZE = env.action_space.n
DISCOUNT_RATE = 0.99
REPLAY_MEMORY = 50000
BATCH_SIZE = 64
BATCH_ITER = 200
TARGET_UPDATE_FREQUENCY = 5
TRAIN_STEP = 5
MAX_EPISODE = 5000
MIN_E = 0.1
MAX_E = 1.0
EPSILON_DECAYING_EPISODE = MAX_EPISODE * 0.01

rList = []
avg_rList = []
epsilon_list = []

def play(mainDQN : dqn.DQN):
    '''
    play the cartpole game
    :param mainDQN:
    :return: None
    '''
    state = env.reset()
    reward_sum = 0

    while True:
        # render cartpole image
        env.render()

        # get action which returns the best reward
        action = np.argmax(mainDQN.predict(state))
        state, reward, done, _ = env.step(action)
        reward_sum += reward

        if done:
            print("Total score: {}".format(reward_sum))
            break
def replay_train(mainDQN:dqn.DQN, targetDQN:dqn.DQN, train_batch:list)->float:
    '''
    train target network and update main network
    :param mainDQN: main neural network
    :param targetDQN: target neural network
    :param train_batch: X batch
    :return:
    '''
    state_array = np.vstack([x[0] for x in train_batch])
    action_array = np.array([x[1] for x in train_batch])
    reward_array = np.array([x[2] for x in train_batch])
    next_state_array = np.vstack([x[3] for x in train_batch])
    done_array = np.array([x[4] for x in train_batch])

    X_batch = state_array

    # predict Y batch with target network
    Q_target = reward_array + DISCOUNT_RATE * np.max(targetDQN.predict(next_state_array), axis=1) * ~done_array

    y_batch = mainDQN.predict(state_array)
    y_batch[np.arange(len(X_batch)), action_array] = Q_target

    # STEP 3, 4: Get loss from target network and update main neural network
    # update main network
    mainDQN.update(X_batch, y_batch)

def copy_network(src_nn:dqn.DQN, dest_nn:dqn.DQN):
    '''
    copy source network(target network) to destination network (main network)
    :param src_net:
    :param dest_net:
    :return: None
    '''
    dest_nn.model.set_weights(src_nn.model.get_weights())
def annealing_epsilon_v2(episode:int, min_e:float, max_e:float, target_episode: int) -> float:
    '''
    returns epsilon
    :param episode:
    :param min_e:
    :param max_e:
    :param target_episode:
    :return:
    '''
    slope = (min_e - max_e)/(target_episode)
    intercept = max_e
    epsilon_list.append(max(min_e, slope*episode + intercept))
    return max(min_e, slope*episode + intercept)



    '''
    return epsilon
    :param episode:
    :return:
    '''
    return 1. / ((episode / 10) + 1)


def main():
    # init
    replay_buffer = deque(maxlen=REPLAY_MEMORY)
    last_500_game_reward = deque(maxlen=500)
    mainDQN = dqn.DQN(INPUT_SIZE, OUTPUT_SIZE, name="main")
    targetDQN = dqn.DQN(INPUT_SIZE, OUTPUT_SIZE, name="target")
    copy_network(mainDQN, targetDQN)

    # train
    for episode in range(MAX_EPISODE):
        # epsilon version 1
        #e = annealing_epsilon_v1(episode)

        # epsilon version 2
        e = annealing_epsilon_v2(episode, MIN_E, 1.0, EPSILON_DECAYING_EPISODE)
        done = False
        life_time = 0
        state = env.reset()

        while not done:
            if np.random.rand() < e:
                action = env.action_space.sample()
            else:
                action = np.argmax(mainDQN.predict(state))
            next_state, reward, done, _ = env.step(action)

           if done:
                reward = -1

            # STEP 1: store into replay memory every steps
            replay_buffer.append((state, action, reward, next_state, done))

            # STEP 5: Update target network every TARGET_UPDATE_FREQUENCY
            if life_time % TARGET_UPDATE_FREQUENCY == 0:
                copy_network(mainDQN, targetDQN)
            state = next_state
            life_time += 1

        rList.append(life_time)

        # STEP 2-1: Load random memory in batch size every TRAIN_STEP
        if len(replay_buffer) > BATCH_SIZE and episode%TRAIN_STEP == 0:
            # STEP 2-2: Iterate train for BATCH_ITER
            for _ in range(BATCH_ITER):
                mini_batch = random.sample(replay_buffer, BATCH_SIZE)
                replay_train(mainDQN, targetDQN, mini_batch)
        last_500_game_reward.append(life_time)
        # get average reward latest 100 episodes
        if episode % 100 == 0:
            avg_reward = np.mean(rList[-100:])
            avg_rList.append(avg_reward)
            print("Episode {} Avg {}".format(episode, avg_reward))

        # finish the game when the average reward of last 500 episodes exceeds 450 (good enough)
        if len(last_500_game_reward) == last_500_game_reward.maxlen:
            avg_reward = np.mean(last_500_game_reward)
            if avg_reward > 450.0:
                print("Game cleared in {} episodes with avg reward {}".format(episode, avg_reward))

                break
    # play
    play(mainDQN)

    # draw result graph
    # average reward of every 100 episodes
    plt.plot(range(len(avg_rList)), avg_rList, color="red")
    plt.show()

    # reward for every episode
    plt.bar(range(len(rList)), rList, color="blue")
    plt.show()

    # epsilon
    plt.plot(range(len(epsilon_list)), epsilon_list, color="green")
    plt.show()

if __name__ == '__main__':
    main()

```

## dqn.py
```python
import numpy as np
from keras.models import Sequential
from keras.layers import Dense
from keras.optimizers import Adam


class DQN:
    def __init__(self, input_size:int, output_size:int, name:str="main") ->None:
        self.input_size = input_size
        self.output_size = output_size
        self.net_name = name
        self._build_network()

    def _build_network(self, h_size=10, learning_rate=0.001)-> None:
        self.model = Sequential()
        self.model.add(Dense(h_size, input_dim=self.input_size, activation='relu'))
        self.model.add(Dense(h_size, activation='relu'))
        self.model.add(Dense(self.output_size, activation='linear'))

        self.model.compile(loss='mse', optimizer=Adam(learning_rate))

        self.model.summary()

    def predict(self, state:np.ndarray):
        state = np.reshape(state, [-1, self.input_size])
        return self.model.predict(state)

    # x_stack : x_batch,y_stack : y_batch
    def update(self, x_stack:np.ndarray, y_stack:np.ndarray)->list:
        # default batch size = 32
        self.model.fit(x_stack, y_stack, epochs=1, verbose=0)
```
