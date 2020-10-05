I am following the DeepLearnPhysics Group's installation guides and tutorials, but I'm not very computer smart, apparently.

I came across [this article](https://packaging.python.org/tutorials/installing-packages/#requirements-for-installing-packages)
I kept getting the following syntax error:

`>>> python --version`

`Traceback (most recent call last):`

  `File "<stdin>", line 1, in <module>`

`NameError: name 'python' is not defined`


"It’s because this command and other suggested commands in this tutorial are intended to be run in a shell (also called a terminal or console). 
See the Python for Beginners getting started tutorial for an introduction to using your operating system’s shell and interacting with Python."


Another common problem that I run into is that of the [Environment Not Writable Error](https://stackoverflow.com/questions/55290271/updating-anaconda-fails-environment-not-writable-error).
It looks like this:

`Error message : EnvironmentNotWritableError: The current user does not have write permissions to the target environment. environment location: C:\ProgramData\Anaconda3`