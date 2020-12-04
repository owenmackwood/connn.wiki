# Tutorial 5

Our previous agent chooses its current action with the minimax algorithm, which traverses the game tree (to some depth) and uses the (often heuristically estimated) value of future states to make that choice. Its reliance on a handcrafted heuristic means that its performance is determined by the quality of the heuristic, and the number of nodes in the tree it can visit each turn.

An alternative to that classic approach is to have the agent learn which actions to choose. There are many ways of accomplishing this, but I will outline a few options below.

## Using a Policy to Make Decisions

The essential problem we're trying to solve is to find a mapping from the set of states S to the set of actions A, known as the policy (&pi;: S &rarr; A). Alternatively, one can learn a probabilistic policy over (action, state) pairs &pi; : A &times; S &rarr; [0, 1], i.e. &pi;(a,s) = Pr(a<sub>t</sub> = a &#8739; s<sub>t</sub> = s). The simplest implementation of such a mapping would be a lookup table, where the keys are (a,) or (a, s), and the values are (s,) or Pr(a &#8739; s) respectively. 

You'll be unsurprised to hear that this approach is not feasible for the same reason that storing the entire game tree is infeasible: the space A &times; S of Connect Four is simply too large. So instead we need to learn a reasonable approximation of &pi;. 

### Monte Carlo Tree Search

As I said in the tutorial, some (most?) might disagree that [Monte Carlo tree search](https://en.wikipedia.org/wiki/Monte_Carlo_tree_search) (MCTS) is a learning algorithm. Strictly speaking it is a heuristic search algorithm. But I do like to think of it as a sort of "online learning" algorithm, because as it runs it "learns" to estimate the value of actions in a given state by sampling the state space (in fact, under certain conditions, it converges to minimax with infinite depth). The sampling process has a deterministic component that balances exploration and exploitation (the selection phase), and a stochastic component (the simulation/roll-out phase). MCTS has the further advantages that it neither requires offline training, nor a heuristic/evaluation function, meaning that no domain expertise is required (outside of knowing which actions are legal in a given state, and the conditions that result in the end of the game).

I recommend you read [this page](https://medium.com/@quasimik/monte-carlo-tree-search-applied-to-letterpress-34f41c86e238) for a more complete explanation of how MCTS works.

Once you've read that and understood the MCTS algorithm, I'd like to point out a few subtle but important points: In some sense, MCTS is trying to learn a _policy_ for the game. That policy chooses an action depending on the expected future _value_ resulting from those actions (where E[V(a &#8739; s)] = number wins that followed taking that action / number of times that action was taken). Specifically, the policy chooses the action that maximises the expected future value: &pi;(s) = max<sub>a</sub> E[V(a &#8739; s)]. The policy is learned by performing a tree search, where the action it takes at each node balances between exploitation (following the current policy) and exploration (exploring other actions). It traverses the tree using this mixture of exploration/exploitation until it reaches a leaf node, and then uses a Monte Carlo method (random roll-out) to obtain an estimate of the value of that action (a future win/loss/draw; this replaces the heuristic of minimax). That value is propagated back up the tree updating the estimated value of those internal nodes, ultimately to the root node (corresponding to the current state). Once enough samples have been obtained to ensure the current policy is based upon a reasonable estimate of the future value of the actions in this state, it takes the action with the maximum future value. 

## Learning &pi;

If we want to learn (offline) an approximate policy map, we need something that is good at approximating functions (a function _maps_ inputs to outputs). An obvious candidate would be a neural network, e.g. a multilayer perceptron or a convolutional neural net. Your network should output the probability associated with taking each action available (i.e. the policy) given the current state as input. The next step is to learn the parameters of your function approximator, through some kind of training. The approach you choose should depend on the availability of labelled training data, availability of computational resources, and importantly: your ambition.

### Use a Rich State Representation

The input to your policy net is some representation of the current state. Simply using the board as-is is not optimal. There are a couple of ways to improve the representation. First, instead of representing each location on the board as a single scalar with three possible values, it is preferable to transform each location into three values LOC=(EMPTY, ONE, TWO). LOC=(1,0,0) if the location is empty, (0,1,0) if it is occupied by player one, and (0,0,1) if it's occupied by player two. This is sometimes called a "one hot" encoding. Second, the policy net should learn to avoid illegal actions: In this case, that it cannot play in full columns. In order to learn this, it's helpful to provide a signal that it can associate with this behaviour. This can be achieved by providing seven additional binary inputs, each one indicating whether a column is full.

### Supervised Learning

To learn a policy in a supervised fashion we need a lot of labelled data. In this setting, labelled data simply means you have a set of game boards (the data) each of which has an associated value (the label). That means you need one of the following:

 * Plenty of humans with both the expertise and patience to label your data
 * An oracle (i.e. something that can provide _true_ values for game boards)
 * Some means of estimating the approximate values of your data (i.e. an heuristic)

Though I assume you don't have access to the first option, the good news is that we have the latter two. Obviously, most of you already have an heuristic function. For the oracle though, there is a C++ implementation of a brute-force Connect Four agent that can evaluate \~12,000 positions per second, and can make use of an opening book that should allow it to achieve oracle-like performance, evaluating the true value of boards within milliseconds. You can find its [source code here](https://github.com/sprekelerlab/connect4). Test your skillz against it [here](https://connect4.gamesolver.org/).

Depending on the complexity of your chosen network, training it may be as simple as performing gradient decent for an objective that minimises its error when predicting the value associated with the actions available from the current board state.

[//]: # (There are also some datasets available on the internet, such as the UC Irvine set of all 8-ply boards, https://archive.ics.uci.edu/ml/datasets/Connect-4)

### Combining Trained Networks with Tree Search

While a policy network by itself might produce decent results, it is unlikely to result in the strongest possible play. This is because if you can afford to, it is always beneficial to look at future game states. It may therefore be advisable to combine the policy net with some kind of tree search, e.g. minimax or MCTS. Such a combination allows you to improve the efficiency of the tree search, by prioritising high-value nodes. 

In the case of minimax, the effectiveness of alpha-beta pruning can be greatly improved by ordering the actions considered according to their corresponding probability as evaluated by the policy net. Importantly, it is also possible to replace your heuristic with a trained "value" network, which takes a board as input and outputs a scalar value (conversely, one can think of your original heuristic as a kind of value network with hand-tuned features!).

For MCTS, a similar sort of substitution is possible. You might consider mimicking AlphaZero by:

 * Traversing the tree (during the Selection phase) according to your policy net by replacing UCT with polynomial upper confidence tree (PUCT)
 * Determining the value of a leaf node by replacing the Monte Carlo roll-out (during the Simulation phase) with a value network's prediction of the board's value (again, the heuristic you wrote is a sort of value net with hand-tuned features)

### Reinforcement Learning

Whether you've trained a policy network using supervised data, or are starting with a randomly initialized network, given sufficient time/resources it is highly advantageous to allow your agent to learn by itself using self-play. We are now way, _way_ outside my area of expertise. So rather than waste your time with my semi-informed ramblings, I'll simply point you to a few relevant resources.

[Lessons From Implementing AlphaZero](https://medium.com/oracledevs/lessons-from-implementing-alphazero-7e36e9054191)

[Value-based Methods](https://github.com/higgsfield/RL-Adventure)

[Policy-Gradient/Actor-Critic Methods](https://github.com/higgsfield/RL-Adventure-2)

### Learning for a Complicated World

For more complicated games, training your policy and value networks using RL starting with random parameters can make it extremely slow to learn. This is because with randomly initialised networks, the agent will play completely randomly at the outset, making it very slow to discover useful or high-value behaviour. But supervised pretraining with data labelled by an oracle or a heuristic may not be feasible due to the complexity of the game. In these cases it can be beneficial to use a technique known as "behavioural cloning". The basic idea is that you use complete records of games played by a competent agent (usually a human) to pretrain your networks in a supervised fashion. This should produce more reasonable behaviour (i.e. competent play) at the beginning of RL-based learning. Using this approach enables RL to more quickly move onto discovering novel (beyond human) strategies. This technique has been used to achieve superhuman performance even in a game as complicated as Star Craft. If you're curious about this, look into AlphaStar.

### Free (as in beer) Compute

If you plan to train large policy or value networks, but don't have access to a powerful GPU or CPU, take a look at these resources:

[Paperspace Gradient](https://gradient.paperspace.com/)

[Google Colab](https://colab.research.google.com/)
