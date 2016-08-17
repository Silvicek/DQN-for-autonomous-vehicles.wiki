### DQN variants
##### Basic DQN
http://www.readcube.com/articles/10.1038/nature14236?shared_access_token=Lo_2hFdW4MuqEcF3CVBZm9RgN0jAjWel9jnR3ZoTv0P5kedCCNjz3FJ2FhQCgXkApOr3ZSsJAldp-tw3IWgTseRnLpAc9xQq-vTA2Z5Ji9lg16_WvCy4SaOgpK5XXA6ecqo8d8J7l4EJsdjwai53GqKt-7JuioG0r3iV67MQIro74l6IxvmcVNKBgOwiMGi8U0izJStLpmQp6Vmi_8Lw_A%3D%3D

##### DDQN
http://arxiv.org/abs/1509.06461

##### DDPG
http://arxiv.org/abs/1509.02971

##### DQN variant + prioritized exp replay
http://arxiv.org/abs/1511.05952

##### Asynchronous one-step DQN
##### A3C ~~asynchronous DDPG (?)
https://arxiv.org/abs/1602.01783
https://github.com/coreylynch/async-rl

### Valid papers
##### End-to-End Training of Deep Visuomotor Policies
http://arxiv.org/pdf/1504.00702v4.pdf


##### Benchmarking Deep Reinforcement Learning for Continuous Control ==> TNPG+TRPO
https://arxiv.org/abs/1604.06778

##### More papers:
https://arxiv.org/abs/1505.00521
http://arxiv.org/abs/1602.07764
https://arxiv.org/pdf/1608.03824v1.pdf
https://arxiv.org/abs/1608.03694
https://arxiv.org/abs/1608.02732
https://arxiv.org/abs/1608.02731
https://arxiv.org/abs/1608.02292
https://arxiv.org/abs/1607.07939
https://arxiv.org/abs/1607.07086

### TOOLS
Theano/Tensorflow ~ Keras

##### GYM
https://gym.openai.com/ => Box2D, MuJoCo

**************

### Notes

* what is the overall goal of the simple simulation?
	* is there a reason to use a robotics simulator? (dynamics should be similar in GYM)
* discrete DQN too slow?
* continuous DQN too fragile?
* discrete makes sense in long run? (forward + turn)
* RNNs necessary for going around an obstacle?
	* neural turing machines? https://arxiv.org/abs/1410.5401 (is this even usable?)
	* simpler - multiple inputs over time

* following trajectories/desired location?
	* if location -> RNNs necessary (?)
	* trajectories -> add orthogonal distance to reward (?) (RNNs)
	* how is this checked on the physical robot?

* more physical models? -> asynchronous is beneficial
* changing environment during simulation? (could be solved by multiple agents)


**************

### Other (usable?) sources
##### Learning functions across many orders of magnitudes
http://arxiv.org/abs/1602.07714

##### Successor Features for Transfer in Reinforcement Learning
https://arxiv.org/abs/1606.05312


https://medium.com/@harvitronix/using-reinforcement-learning-in-python-to-teach-a-virtual-car-to-avoid-obstacles-6e782cc7d4c6#.atx7hm5xo
