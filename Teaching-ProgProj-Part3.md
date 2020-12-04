# Tutorial 3

By now I expect that most of you will have working implementations of the `common` module functions and their corresponding tests (see [Tutorial 2](Teaching-ProgProj-Part2)). Hopefully you've finished `agent_random` and begun implementing the minimax/negamax (with alpha-beta pruning) agent. In the process of developing it, you will very likely make some errors. While properly written tests should catch many of these errors, diagnosing where and why they are occuring can nevertheless be challenging. This is where a debugger becomes helpful.

## Debugging

Debuggers are arguably the most important tool for diagnosing a misbehaving program. While you can use the standard Python debugger [pdb](https://docs.python.org/3/library/pdb.html), I encourage you to use PyCharm's debugger, as it makes many common debugging tasks trivial. Rather than write my own guide to the PyCharm debugger, I recommend starting [here with this official introduction](https://www.jetbrains.com/help/pycharm/part-1-debugging-python-code.html). Once you've read that very basic guide, you might consider reading [the more extensive documentation](https://www.jetbrains.com/help/pycharm/debugging-code.html). Pay attention to the keyboard shortcuts, because using them will make you vastly more efficient. Note that the keyboard shortcuts are OS specific, so be sure to select your OS in the dropdown at the top of the documentation website (if you're using Ubuntu, choose GNOME).

Particurly important sections of the documentation are:

 * [Breakpoints](https://www.jetbrains.com/help/pycharm/using-breakpoints.html)
 * [Examine suspended program](https://www.jetbrains.com/help/pycharm/examining-suspended-program.html)
 * [Evaluating Expressions](https://www.jetbrains.com/help/pycharm/evaluating-expressions.html)
 * [Step through the program](https://www.jetbrains.com/help/pycharm/stepping-through-the-program.html)
 * [Viewing as Array or DataFrame](https://www.jetbrains.com/help/pycharm/viewing-as-array.html)

## Object-Oriented Programming and Other Programming Paradigms in Python

"Programming paradigms are a way to classify programming languages based on their features." ([taken from Wikipedia](https://en.wikipedia.org/wiki/Programming_paradigm)). The *object-oriented programming* (OOP) paradigm is just one of many approaches for specifying the computation that you want a computer to carry out for you (possibly most famously typified by the Smalltalk programming language and more recently Java). Other common paradigms include *procedural programming* (examples of languages predominantly defined by this paradigm include C and Fortran), and *functional programming* (see Common Lisp, Haskell, etc.). The Python programming language permits one to write code in all three of these styles (object-oriented, procedural, and functional).

Procedural programming is essentially what most of us do when we write a typical Python function: We've gathered together a bunch of "imperative" statements that tell the computer what operations to carry out, and their order, to change its state (e.g. how to modify either the arguments passed to the function, or some global state). Functional programming is a form of declarative programming: you "declare" the properties of the desired result (as a series of function applications), but not how to compute it. I won't go into functional programming in Python, but for those of you that are curious, see [this page](https://docs.python.org/3/howto/functional.html). Having said that, I should emphasize that just because your program contains *functions*, doesn't make it written in a *functional* style.

In Python, while everything is an object ([see here for an explanation](https://oznetnerd.com/2017/07/14/python-everything-object-first-class-citizens/)), it is not strictly necessary to write your own programs using the object-oriented paradigm. Occasionally it does make sense to write your own classes, that have methods operating on the attributes of the instances of the class. If you want to learn more about OOP in Python, I recommend you download [this Jupyter notebook](https://github.com/sprekelerlab/wiki/blob/master/teaching/progproj/oop-tutorial.ipynb) and work through it. Even if you have prior experience with OOP (including in Python), I would still suggest taking a few minutes to look at it.

Just run the command `jupyter notebook` in the directory you downloaded the notebook into.

