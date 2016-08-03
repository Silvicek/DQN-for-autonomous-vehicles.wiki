So far tested:

## Task: go forward and evade obstacles

* **DQN**
	* unsatisfactory results

* **DDPG with prioritized replay** 
	* unsatisfactory results

* **DDDQN**
	* looks the best so far

## Task: hit a target

* **DDDQN** with pseudo RNN 
	* it's necessary to provide feedback and reward history to the network
	* before adding full RNNs, i tried a simple NN with reward and action history to the state description
	* this enables the net to locate the target, see https://youtu.be/h1B5fKoQPzI (because of a reward function error, it's more beneficial for the agent to do a few 'laps' before hitting the target - this should be easily fixed)


------------------------------
## TODO list