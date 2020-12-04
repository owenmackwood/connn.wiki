# Tutorial 2

By now, you should have a PyCharm project with the correct layout, and an implementation of the core Connect Four functions (plus their associated tests). The next step is to get those projects into a git repository. We begin by creating an empty repository on the GitHub server, and cloning it onto our local computer.

## SSH keys

Once you have a GitHub account, follow [these instructions](https://help.github.com/en/github/authenticating-to-github/connecting-to-github-with-ssh) to generate (or find an existing) SSH key-pair. Then add the public key to your GitHub account [here](https://github.com/settings/keys). This will allow you to push and pull from GitHub without typing in your password each time.

## Git for students using Windows

If you're using Linux or MacOS, skip this section since those operating systems don't require any special set-up for git.

There are a couple of options for using git on Windows. The first is to use [Git for windows](https://gitforwindows.org/), which includes Git BASH, a linux shell emulator. The second option is to use [Windows Subsystem for Linux](https://docs.microsoft.com/en-us/windows/wsl/faq), and install bash & git (though this option may require a more complicated set-up, see [here](https://medium.com/faun/how-to-use-git-and-other-linux-tools-in-wsl-on-windows-4c0bffb68b35)).

## GitHub

Upon clicking the "New" repository button on the GitHub website you will be asked to enter its name. You should also choose to "Initialize this repository with a README", and add a `.gitignore` file for a Python project. Feel free to choose whichever license you prefer.

You will now be presented with your empty repository. Click the "Clone or download" button, make sure "Clone with SSH" is selected, and click the button that copies the URL to your clip-board. Open the command-line (terminal), go to the directory where you want to keep your project with `cd <dir>` (e.g. `cd ~/codebase/`, where `~` means your home directory), and type `git clone git@github.com:<git user>/<git repo>.git` (the part following `git clone` comes from the "Clone with SSH" step).

You should now have a local copy of the repository in the directory `./<git repo>`. If you list the contents of that directory with `ls -la` you should see something like:

```bash
drwxrwxr-x  6 owen owen 4096 Apr 28 12:10 .
drwxrwxrwx 22 owen owen 4096 Apr 28 10:45 ..
drwxrwxr-x  8 owen owen 4096 Apr 28 12:06 .git
-rw-rw-r--  1 owen owen 1834 Apr 28 11:37 .gitignore
-rw-rw-r--  1 owen owen 1070 Apr 28 10:45 LICENSE
-rw-rw-r--  1 owen owen   10 Apr 28 10:45 README.md
```

Next we'll copy our project files into the repository's working directory with the command `cp -rT <projdir> <repodir>`. It is crucial that you *not* have trailing `/` characters in the `<projdir>` or `<repodir>` for that copy command! Verify you've successfully copied the project into the repository's working directory by running the list command again. It should look like this:

```bash
drwxrwxr-x  6 owen owen 4096 Apr 28 12:10 .
drwxrwxrwx 22 owen owen 4096 Apr 28 10:45 ..
drwxrwxr-x  4 owen owen 4096 Apr 28 10:58 agents
drwxrwxr-x  8 owen owen 4096 Apr 28 12:06 .git
-rw-rw-r--  1 owen owen 1834 Apr 28 11:37 .gitignore
drwxrwxr-x  3 owen owen 4096 Apr 28 11:31 .idea
-rw-rw-r--  1 owen owen 1070 Apr 28 10:45 LICENSE
-rwxrwxr-x  1 owen owen  190 Apr 28 11:36 main.py
drwxrwxr-x  2 owen owen 4096 Apr 28 10:58 __pycache__
-rw-rw-r--  1 owen owen   10 Apr 28 10:45 README.md
```

Once you've copied your project into the repo directory, you should do all future development work in that directory. Consider deleting the old project directory (but only after you're certain the copy operation was successful!).

We're now ready to start working with `git`.

## First steps with Git

Now that we have our project files copied into the repository's working directory, let's see what git's view of the working directory is. Inside the repository working dir, run `git status`. You should see something like:

```
On branch master
Your branch is up to date with 'origin/master'.

Untracked files:
  (use "git add <file>..." to include in what will be committed)

    .idea/
    agents/
    main.py
```

If you're on Mac OS, you'll also probably have a file `.DS_Store` listed. Things like `.idea` (the PyCharm project) should not go in the repository, so we want to avoid accidentally adding them. This is achieved by using the `.gitignore` file, which you'll be shocked to learn, tells git to... ignore files (that match certain patterns).

In the `.gitignore` file add the lines:

```
# PyCharm project settings
.idea/
# Mac folder attributes file
.DS_Store
```

Now run `git status` again. It should now list only the `.gitignore` file, `agents` directory, and `main.py`. There should be no mention of `.idea` because git is now ignoring it, as per your request.

### Staging changes for commit

We can finally tell git to start tracking our program source. Since we want to add all of the untracked files to the repository, we can use `git add .` (the period indicates the current directory, so it will add all untracked files recursively starting here). If you have untracked files you don't want to add, and for some reason can't add them to the `.gitignore` file, then you can specify which files to add with `git add <path specifier>` (you can specify multiple files or paths).

Run `git status` again. You should see something like:

```
On branch master
Your branch is up to date with 'origin/master'.

Changes to be committed:
  (use "git reset HEAD <file>..." to unstage)

    modified:   .gitignore
    new file:   agents/__init__.py
    new file:   agents/common.py
    new file:   agents/agent_minimax/__init__.py
    new file:   agents/agent_minimax/minimax.py
    new file:   agents/tests/__init__.py
    new file:   agents/tests/test_common.py
    new file:   main.py
```

Running `git add` does not put (new or changed) files into the repository. It merely "stages" (prepares) them to be committed to the repository. This staging is useful because it allows you to compose/design a commit before actually performing it, which is especially helpful for larger commits.

### Configuring git user info

Before commiting our changes, we need to configure our user name and email so that git (and more importantly, GitHub) knows who's responsible for the changes. Run the following commands:

```bash
git config --global user.name "Your Name"
git config --global user.email <your-email>
```

The e-mail address you enter should be the one you use for your GitHub account. If you only want to set these values for this repo (e.g. if you have other repos on your computer that use another GitHub account), then you can use `--local` instead of `--global`.

### Committing changes to the local repo

We've now staged the Python source files (and the modified `.gitignore`), it's time commit them to the repository using `git commit -m "<some informative message>"`. After committing, run `git status` and you should see something like:

```
On branch master
Your branch is ahead of 'origin/master' by 1 commit.
  (use "git push" to publish your local commits)

nothing to commit, working tree clean
```

### Pushing changes to the remote repo

There are two things of note in the output from the previous section. First, your working directory ("working tree") and your local repo are "synchronised", i.e. there are no changes in your working directory missing from the local repo. Two, your local repo has a commit that is not in the GitHub copy of the repo ("origin/master", where "origin" refers to the remote repository from which this repo was cloned, and "master" refers to the branch name). To send the changes from your local repo to the remote GitHub repo, run `git push`.

Congratulations, you've just published your code on GitHub!

### Added a file by mistake?

You can untrack files by running `git rm --cached <filename>` or `git rm -r --cached <dirname>`, and then commiting the changes. This will not delete your local copy, but might lead to deletion of those files for other users that pull the commit from your repository. So only do this if no one has cloned your repo yet, or if you don't care that it deletes the file for other users.

## Further reading on Git

The basic git workflow is pretty straightforward: Make changes in your working directory, stage those changes (`git add <filename>`), commit them to your local repo (`git commit -m "<useful message>"`), push them to the remote (`git push`). Unfortunately, things can get more complicated, especially when collaborating with others.

I highly recommend you read the git book, [found here](https://git-scm.com/book). In particular, I would encourage you to read [Chapter 10. Git Internals](https://git-scm.com/book/en/v2/Git-Internals-Plumbing-and-Porcelain) and actually run the commands they use in their examples. Having a basic familiarity with the internals of git is fantastically illuminating and will help you understand *why* certain git commands are necessary, and what they're doing under the covers.

### Line endings and Git

If you're working on Windows, or you store your code on an NTFS (Windows) partition, be sure to read [this](https://help.github.com/en/github/using-git/configuring-git-to-handle-line-endings).

## Week 2 Task

Add the following code to your `agents.common` module:

```python
from typing import Callable, Tuple

class SavedState:
    pass


GenMove = Callable[
    [np.ndarray, BoardPiece, Optional[SavedState]],  # Arguments for the generate_move function
    Tuple[PlayerAction, Optional[SavedState]]  # Return type of the generate_move function
]
```

And the following code to your `main.py` file:

```python
import numpy as np
from typing import Optional, Callable
from agents.common import PlayerAction, BoardPiece, SavedState, GenMove

def user_move(board: np.ndarray, _player: BoardPiece, saved_state: Optional[SavedState]):
    action = PlayerAction(-1)
    while not 0 <= action < board.shape[1]:
        try:
            action = PlayerAction(input("Column? "))
        except:
            pass
    return action, saved_state


def human_vs_agent(
    generate_move_1: GenMove,
    generate_move_2: GenMove = user_move,
    player_1: str = "Player 1",
    player_2: str = "Player 2",
    args_1: tuple = (),
    args_2: tuple = (),
    init_1: Callable = lambda board, player: None,
    init_2: Callable = lambda board, player: None,
):
    import time
    from agents.common import PLAYER1, PLAYER2, GameState
    from agents.common import initialize_game_state, pretty_print_board, apply_player_action, check_end_state

    players = (PLAYER1, PLAYER2)
    for play_first in (1, -1):
        for init, player in zip((init_1, init_2)[::play_first], players):
            init(initialize_game_state(), player)

        saved_state = {PLAYER1: None, PLAYER2: None}
        board = initialize_game_state()
        gen_moves = (generate_move_1, generate_move_2)[::play_first]
        player_names = (player_1, player_2)[::play_first]
        gen_args = (args_1, args_2)[::play_first]

        playing = True
        while playing:
            for player, player_name, gen_move, args in zip(
                players, player_names, gen_moves, gen_args,
            ):
                t0 = time.time()
                print(pretty_print_board(board))
                print(
                    f'{player_name} you are playing with {"X" if player == PLAYER1 else "O"}'
                )
                action, saved_state[player] = gen_move(
                    board.copy(), player, saved_state[player], *args
                )
                print(f"Move time: {time.time() - t0:.3f}s")
                apply_player_action(board, action, player)
                end_state = check_end_state(board, player)
                if end_state != GameState.STILL_PLAYING:
                    print(pretty_print_board(board))
                    if end_state == GameState.IS_DRAW:
                        print("Game ended in draw")
                    else:
                        print(
                            f'{player_name} won playing {"X" if player == PLAYER1 else "O"}'
                        )
                    playing = False
                    break

if __name__ == "__main__":
    human_vs_agent(user_move)
```

If you've correctly implemented the functions assigned last week, you should now be able to play a game of Connect 4 against yourself. How fun!

Your task this week is twofold: 

 1. Implement an agent that plays randomly
 2. Begin implementation of your agent that uses Minimax with alpha-beta pruning (or equivalent)

The random agent will live in its own package (`agents.agent_random`), and will contain a file called `random.py` that implements a function of type `GenMove`:

```python
def generate_move_random(
    board: np.ndarray, player: BoardPiece, saved_state: Optional[SavedState]
) -> Tuple[PlayerAction, Optional[SavedState]]:
    # Choose a valid, non-full column randomly and return it as `action`
    return action, saved_state
```

Your random agent package `__init__.py` file should contain:

```python
from .random import generate_move_random as generate_move
```

As you learned last week, this will allow you to write `from agents.agent_random import generate_move`. If you put that import in your main script, you can then call `human_vs_agent(generate_move)` and play against the random agent.

This random agent (aside from being boring to play against) will serve as a useful baseline to compare your minimax agent against.

## Minimax with alpha-beta pruning

If you've made it this far (congratulations!), it's time to start the first substantial task of the semester.

While Connect 4 is a [solved game](http://www.informatik.uni-trier.de/~fernau/DSL0607/Masterthesis-Viergewinnt.pdf), it nevertheless provides an interesting platform to learn the basics of algorithmic game-play.

The agent you implement will use some variant of the [Minimax algorithm](https://en.wikipedia.org/wiki/Minimax), which attempts to minimize the possible loss for a worst-case scenario (i.e. it assumes the opponent will be trying to create a worst-case scenario for you, each time it makes a move). It does this by looking at possible moves that might be taken in the future by itself and its opponent. This set of future game-states forms a tree, and so Minimax is essentially a tree search algorithm.

On its face, this appears to be a pretty straightforward problem: Just exhaustively build the game tree, and only choose actions that lead to wins. Unfortunately, for a 6x7 board the number of possible board configurations is... large (4,531,985,219,092 to be precise). If you somehow stored this tree using a single byte per board, it would take over 4,500 GB of memory.

The solution that Minimax-based approaches typically employ is to evaluate the game tree down to some fixed depth (say, 4 moves into the future), and then assigns a value/cost to that board state by applying a [heuristic](https://en.wikipedia.org/wiki/Heuristic_(computer_science)).

While naïve Minimax is an effective solution to the problem of choosing your agents next action, it is not terribly efficient. To see why, consider a Minimax algorithm that looks two moves into the future (its own move, then its opponent's response), and how it would evaluate the following mini-board:
```
  X
O OO
X XO
====
0123
```
The agent is playing `X`. It begins by considering its opponents possible responses to it playing in column 0 (the game sub-tree). None of the responses lead to an immediate end state, so it assigns a cost to each board resulting from those responses. The cost then of playing column 0 is taken to be the maximum of those costs (since it is assumed the opponent will choose the worst-case outcome for our agent). Let's imagine that cost is 5.

The agent next considers the game sub-tree that results from playing in column 1. It will soon see that its opponent will immediately win by responding in column 1. Surely this cost is higher than 5 (the worst-case cost of playing column 0). Standard Minimax will continue to consider all of its opponents other potential responses (i.e. what happens if the opponent plays column 2 or 3), despite the fact that playing in column 1 will clearly lead to a very bad outcome. This additional computation is unnecessary, and can be skipped because playing column 1 results in a worse worst-case than playing in column 0.

Eliminating this inefficiency is what [alpha-beta pruning](https://en.wikipedia.org/wiki/Alpha%E2%80%93beta_pruning) does.

Finally, instead of Minimax, you might consider implementing [Negamax](https://en.wikipedia.org/wiki/Negamax).

## What the heck is `SavedState` for?

I often get questions about the purpose of the `SavedState` argument to the `generate_move` function. The idea is that the first time in a game that `generate_move` is called, the value of that argument is `None`. Then in the process of choosing its first action, your agent might do a bunch of computation that it could reuse for future moves. Instead of just throwing that away, you can put it in an instance of your `SavedState` class, e.g. 

```python
class SavedState:
    def __init__(self, computational_result):
        self.computational_result = computational_result
```

Your agent then returns that object as the second value of the returned tuple (recall that the type of the return value for the `generate_move` function is `Tuple[PlayerAction, Optional[SavedState]]`). The next time your agent's `generate_move` function is called, that exact object you returned will be passed back in as the third argument. You can then resume your computation using the previous result. This approach is not very useful for minimax, but in the next phase of the project where you're using different algorithms it can save your agent some work on each move. 

If you don't need or want any saved state, then you just make the second value in the returned tuple `None` (or equivalently, return the `saved_state` that was passed in).

# PLEASE DO NOT USE ANYONE ELSE'S CODE!

While there are plenty of Python Minimax/Negamax implementations freely available, I would strongly encourage you to not look at (or god forbid, copy!) them. Doing so would defeat the entire purpose of this exercise, and you'll only be cheating yourself of the opportunity to improve your programming skills.

Have fun, and don't hesitate to ask questions!
