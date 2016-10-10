## Task: go forward and evade obstacles

* **DQN**
	* unsatisfactory results

* **DDPG with prioritized replay** 
	* unsatisfactory results

* **DDDQN**
	* looks the best so far

## Task: hit a target

* **DDDQN with pseudo RNN**
	* it's necessary to provide feedback and reward history to the network
	* before adding full RNNs, i tried a simple NN with reward and action history to the state description
	* this enables the net to locate the target, see https://youtu.be/4ysFSQnfYV0

------------------------------
## TODO list
	* DDDQN with GRU's (+ input reward?)
	* force driven simulation (?)
	* enable server runs -> email
------------------------------
### 2.8.2016
	* attempted metacentrum runs, fails because of pygame -> leads to missing C libraries (solvable without root?)
	* created the hit target task (in branch gym/target)
	* testing old and new tasks with larger nets

### 3.8.2016
	* enabled video recording
	* fixed target creation + reward function
	* pygame still not working 
	* more tests

### 4.8.2016
	* tests
	* still resolving server runs

### 5.8.2016
	* fixed model saves
	* angle added to the state description -> learning successful
	* testing with obstacles

### 7.8.2016
	* fixed reproducibility - due to some unknown error, npy weights acted differently after loading from file
	* testing with obstacles, results can be seen at https://youtu.be/4ysFSQnfYV0
### 8.8.2016
	* LSTM instead of pseudo RNNs - in branch DQN-.../rnn
### 9.8.2016
	* both rnn/dense available from the same script, merged in master
	* network creation from arguments
	* metacentrum finaly working
	* running meta tests
### 10.8.2016
	* setting up more meta tests
### 14.+15.8.+16.8.
	* more testing (network parameters, rewards, episode changes) -> still not enough
	* figuring out reproducibility -> the system needs randomization even for target network (?!)
	* reading papers

### 17.8.-2.9.
	* researching and implementing exploration techniques
	* implementing prioritized exp. replay
	* more testing including brute-force parameter search

### 3.9.
	* reworking the brute-force tests to run on more CPUs

### 4.9.
	* figuring out run ireproducability across multiple machines (training performs much worse on meta)
	* figured out, retrained - this time ok results
### 5.9.
	* testing with collisions not ending the episode -> no meaningful results

### 7.9.
	* creating the evolution runs -> succesfully created using the DEAP framework
	* multiple CPU runs is problematic on meta -> dealing with that
### 7.-9.9.
	* constant emails with meta -> the scoop modul isnt working
### 10.9.
	* implementing 'value based exploration' + fixes (?)

### 11.9. + 12.9.
	* fixed major issues with the ACar environment, performance went up
### 13.9.
	* finished 'value based exploration'
### 14.9.
	* evolution finally fixed on meta, running tests
### 19.9.
	* fixing evolution + running larger evo runs
### 20.+21.9.
	* implementing astar as a reward condition

### 27.+28.9.
	* debugging exploration techniques -> score rose to 90%
	* various tests, found good training settings -> score rose to 99%
### 30.9.
	* creating and testing new maze environment