# Notes from Noah's IPython Notebook + Github repo + Tapas demo

## Step 1: Connecting to Tapas

See the [[Connecting to tapas via SSH|HOWTO-ssh-into-tapas]] tutorial for
information on setting up your connection. If everything from this tutorial is
setup correctly, then you should be able to ssh into tapas with the command `ssh
tapas`. This will also open up a tunnel through which you can connect to the
jupyterhub on tapas. Just direct a web browser to
[`http://localhost:8000`](http://localhost:8000).


## Step 2: Create a repositorry

Navigate to `github.com` and create a new repository:
* Name: ipynb-example
* Description:  
  A demonstration of how to structure python repositories that combine notebooks with a library.
* Initialize with README, Python gitignore, MIT license

In a terminal on tapas, clone the repository.


## Step 3: Fix the gitignore file

We want to make sure that we don't accidentally commit python notebooks unless
they are inteded as documentation. To do this, we put a few instructions in the
`.gitignore` file in the repository root:

```
# Ignore all notebooks...
.*.ipynb
# ...Except notebooks that are in the doc directory.
!/doc/*.ipynb
# ...Or notebooks that are owned by someone.
!*.owner-*.ipynnb
# Always ignore everything in the scratch directory.
/scratch/
# Except for the README.md file.
!/scratch/README.md
```

Notice that the like `!*.owner-*.ipynb` essentially says that, although ipython
notebooks can't be committed, notebooks whose names look like, for example,
`workspace.owner-nben.ipynb` can be committed. This is because sometimes you
want to be able to commit a notebook that contains your own work. If you name
your notebook such that it is unambiguously yours (i.e., nobody else should edit
it), then this is allowed.

The `scratch` diectory is included in the gitignore file as well. This is
because it is often useful to have work-in-progress notebooks that are neverr
committed. You can go ahead and create this directory now.


## Step 3: Make an example notebook

At this point, we can go to jupyterhub and log in. We should get a jupyter-lab
interface. We can navigate to the `ipynb-exampl` directory for the repository,
then to the `scratch` directory, then we can create a notebook `work.ipynb` with
a Python kenrel.

To start, we can import some libraries:

```python
import sys
import os
import numpy as np
import pandas
```

If we evaluate this, however, it will likely fail. This is because we haven't
installed these libraries! To do this, we go back to the terminal.


## Step 4: Setup Conda and install libraries

See the [[Tutorial on setting up conda|HOWTO-Setup-Conda]] to setup conda. Once
you have created an environment and installed it for Jupyterhub, we want to make
sure to actually install the relevant libraries:

```bash
> conda install pandas numpy scipy scikit-learn ipykernel
```

Once this is done, we should now be able to reopen jupyterhub and change the
kernel to the DSSG kernel that we just installed.

In Jupyter:
* Log out and back in; open the same notebook; under the Kernel menu, select
  "Change Kernel.." and select the DSSG kernel that we just installed.
* Reevaluate the cell and it should work now!


## Step 5: Setup the notebook details

Before we get much farther, let's organize our notebook a little:
* We should give it a title and minimal documentation, even if it's just a
  scratch notebook. Start with a title (in markdown):
  `# Noah's Examplib Scratch Notebook`
* And a description cell:
  ```
  This notebook is a prototyping and analysis space for development of the examplib project.

  It can be used as a rough template for scientific projects that intend to incorporate ipython notebooks into both the development and the documentation of their software.

  Author: [Noah C. Benson](mailto:nben@uw.edu)
  ```

I typically put a configuration section right after these descriptiosn so that
people later trying to replicate this notebook know where to go to put things
like paths to data or custom variables:  
* `## Configuration`
* And a description:  
  ```
  This section is intended to be customized by the notebook user. Typically, these
  customizations are for telling the rest of the notebook where on the filesystem
  the project data can be found. 
  ```

For this example notebook, we're going to be using the unix dictionary words
file as a simple example, so let's define where this file lives here, in case a
future user stores this file somewhere else:
```
words_path = '/usr/share/dict/words'
```

Now let's make in initialization section. This section will contain code that
imports libraries, loads data, and performs and preprocessing:  
* `## Initialization`
* And the description:
  ```
  This section of the notebook contains code for importing libraries, loading
  the relevant data, and preparing the python environment for analysis of those
  data.
  ```
* Let's load in our trivial sample dataset (the words file):
  ```
  words = pandas.read_csv(words_path)
  words
  ```
* Okay, clearly pandas interpreted the first word as a header so annd loaded the
  rest of the file as a dataframe with just one column. We can fix the header
  problem with an option to the `read_csv` function:
  ```
  words = pandas.read_csv('/usr/share/dict/words', header=None)
  words
  ```
* This is great, but we really just want a list of the words, not the dataframe:
  ```
  words = pandas.read_csv('/usr/share/dict/words', header=None)
  words = words.values
  words
  ```
* This gives us a `n` by 1 matrix, so it seems like we want these flattened:
  ```
  words = pandas.read_csv('/usr/share/dict/words', header=None)
  words = words.values.flatten()
  words
  ```
* And let's trim the words that include characters with accents and such.
  ```
  words = pandas.read_csv('/usr/share/dict/words', header=None)
  words = words.values.flatten()
  words = [w for w in words if isinstance(w, str) and w.isalpha()]
  words
  ```

This works, but it's complex enough that maybe we want to make it into a simple
function:

```
def load_words(filename):
    """
    `load_words(filename)` yields a list of the words in the Unix-style
      dictionary text-file (`filename`).
    
    Example:
      `word_list = load_words('/usr/share/dict/words')`
    """
    import pandas
    words = pandas.read_csv(filename, header=None)
    words = words.values.flatten()
    words = [w for w in words if isinstance(w, str) and w.isalpha()]
    return words
```

We can test this function in the notebook:
```
words = load_words(words_path)
words
```

So this works, but it's even complex enough that maybe we want it to be saved in
github. So we don't want this in the notebook. Instead, we will start a python
library that can be github-controlled.


## Step 6: Create a Python Library

Setting up a python libray is as easy as making a directory with the library's
name and putting an `__init__.py` file in that directory with code for
initializing the library. There are many other details required for a good
library that will be distributed, but that is a separate topic--for now we will
just do the bare minimum. An introduction (there are many available) on this
topic can be found [here](https://www.pythoncentral.io/how-to-create-a-python-package/#:~:text=Steps%20to%20Create%20a%20Python%20Package&text=All%20you%20need%20to%20do,py%20file%20in%20the%20directory).

* In the terminal:
  * `mkdir examplib`
  * `cd examplib`
  * Note that I use emacs, but you can use your own editor on your local machine
    if you mount the file system using sshfs, or you can use an editor like `vi`
    or `nano` on `tapas`.
    ```
    emacs __init__.py
    ```
  * The init file is the part of the library that gets initially loaded.
    For starters we should include a doc string:
    ```python
    """
    Examplib is a library for demonstrating how to develop project libraries using a
    notebook as a REPL/development environment.
    """
    ```
  * It's good practice to put actual core functions in another file to
    improve encapsulation and clean up the namespaces. So let's open a new file
    `util.py`.
  * In this file, we insert our function:
    ```
    """
    The examplib.util namespace contains definitions of utility functions
    For the examplib library.
    """

    def load_words(filename):
        """
        `load_words(filename)` yields a list of the words in the Unix-style
          dictionary text-file (`filename`).
    
        Example:
          `word_list = load_words('/usr/share/dict/words')`
        """
        import pandas
        words = pandas.read_csv(filename, header=None)
        words = words.values.flatten()
        words = [w for w in words if isinstance(w, str) and w.isalpha()]
        return words
    ```
  * Okay, save this and go back to `__init__.py`
  * In `__init__.py`, we append a line after the docstring:
    `from .util import load_words`
  * This imports the function into the main library. Go ahead and save the file
    then we go back to Jupyter.


## Step 7: Import the `examplib` in the notebook

Now we just need to get the function from our library loaded into the
notebook. To do this we go back to the jupyter notebook from earlier and insert
a new cell at the bottom of the `Initialization` section:

```python
sys.path.append('/home/sample/ipynb-example')
import examplib
```
Notice that the first line in this cell adds the `'/home/sample/ipynb-example'`
directory to the python system path. This tells Python that it should look in
this directory for Python packages/libraries. Since the `examplib` directory,
which is in the `'/home/sample/ipynb-example'` directory, contains an
`__init__.py` file, Python will automatically recognize this as a library.

Note that we have to put the library on the path in this example, but this is
because we are developing it--once we have finished the library and installed it
in the python system paths, this `sys.path.append(...)` line won't be necessary.

Regardless, we can now go ahead and use the function in the library instead of all
of our earlier code:

```
words = examplib.load_words(words_path)
words
```

This works!


## Step 8: Writing tests

Critically, we did more than just write the `load_words()` function during all
this--we also tested it in the notebook! This is a really important part of writing
libraries and is one that notebooks are very useful for because you can edit and
test code interactively. So as a matter of good practice, let's write some
tests.  I'm going to use the unittest framework because it is simple/easy but
there are others that are just as good.

Explainning how the unittest framework works is perhaps a bit beyond the scope
of this document, but [this page](https://pythontesting.net/framework/unittest/unittest-introduction/)
gives a good introduction (there are many other pages that explain unittest as
well). The following notebook cell sets up a few simple tests:

```
import unittest

class TestUtils(unittest.TestCase):
    """
    The TestUtils class is a unittest TestCase child-class. It coordinates
    unittesting of the examplib.util namespace.
    """
    
    words_path = '/usr/share/dict/words'
    
    def test_load_words(self):
        """
        Tests the loading of the dictionary file.
        This test uses the WORDS_PATH environment variable to find
        the dictionary words file; if this is not defined, then it
        tries both /usr/share/dict/words and /usr/dict/words.
        """
        import examplib
        # First load the words
        words = examplib.load_words(TestUtils.words_path)
        # The words should be a list.
        self.assertIsInstance(words, list)
        # The list should be non-empty.
        self.assertGreater(len(words), 0)
        # The words should all be strings.
        self.assertTrue(all(isinstance(w, str) for w in words))
        # The words should all be alphanumeric.
        self.assertTrue(all(w.isalpha() for w in words))
        # Great, things seem to be working!
        return True
```

Running tests with `unittest` is a little unusual in a notebook:
`unittest.main(argv=[''], verbosity=2, exit=False)`. We should find, when we
evaluate this code, that our tests pass. So let's move it to a test module in
the examplib package. This will let us run it from the command-line.

To do this, we go back to the terminal. We start by making a directory
`examplib/test` then make an `__init__.py` file for it (with the `__init__.py`
file, Python will interpret `test` as a submodule. You may want to to separate
your tests out into individual files like you would for your main namespace, but
for now I'm just going to put these tests in the `__init__.py` file.

```
"""
The examplib.test namespace contains tests for the examplib library.
Tests for examplib use the unittest library. You can run these tests from the
command line:

> python -m unittest examplib.test
"""

import unittest

class TestUtils(unittest.TestCase):
    """
    The TestUtils class is a unittest TestCase child-class. It coordinates
    unittesting of the examplib.util namespace.
    """

    words_path = '/usr/share/dict/words'

    def test_load_words(self):
	"""
        Tests the loading of the dictionary file.
        This test uses the WORDS_PATH environment variable to find
        the dictionary words file; if this is not defined, then it
        tries both /usr/share/dict/words and /usr/dict/words.
        """
	import examplib
	# First load the words
	words = examplib.load_words(TestUtils.words_path)
	# The words should be a list.
	self.assertIsInstance(words, list)
	# The list should be non-empty.
	self.assertGreater(len(words), 0)
	# The words should all be strings.
	self.assertTrue(all(isinstance(w, str) for w in words))
	# The words should all be alphanumeric.
	self.assertTrue(all(w.isalpha() for w in words))
	# Great, things seem to be working!
	return True

if __name__ == "__main__":
    unittest.main()
```

We can save this then drop back to the shell to run our tests. From the
 `ipynb-exampl` directory that contains the `examplib` directory:
```bash
> python -m unittest examplib.test
```


## Conclusion

Obviously there are many other details around the outline in this demo. Feel
free to reach out with questions or thoughts!
