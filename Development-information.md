Encouraging more people to help develop pvlib-python is essential to our success. Therefore, we want to make it as easy as possible for people to make high-quality contributions.

Easy ways to contribute
-----------------------
Here are a few ideas for how people new to pvlib-python, git, or even Python itself can help.

* Make issues and contribute to the conversation about how to resolve them.
* Read issues and pull requests that other people created and contribute to the conversation about how to resolve them.
* Improving the documentation and the unit tests are great ways to get started and to get experience using git/github.
* Improve the tutorials or write new ones that demonstrate how to use pvlib-python in your area of expertise.
* If you have MATLAB experience, you might be able to help us keep pvlib-python up to date with PVLIB_MATLAB or help us develop common unit tests. For more, see [here](https://github.com/pvlib/pvlib-python/issues/2) and [here](https://github.com/pvlib/pvlib-python/issues/3).
* Tell your friends and colleagues about pvlib-python.

Development guidelines
----------------------
The pvlib-python development process usually looks something like this:

1. Create an issue and get initial feedback from users and maintainers. If the issue is a bug report, please include the minimum amount of code needed to reproduce the problem and the output.
2. Fork the the repo and start your development, preferably in a clean environment. This [astropy guide](http://astropy.readthedocs.org/en/latest/development/workflow/virtual_pythons.html) is a good reference for virtual environments. If you use [Anaconda](https://store.continuum.io/cshop/anaconda/) / [conda](http://conda.pydata.org/docs/index.html) have a look at [this page](http://conda.pydata.org/docs/faq.html#env) 
2. Some pull requests should be started before you're finished with your improvements. This gives everybody an easy way to comment on the code and can make the process more efficient.
2. You must include documentation and unit tests for any new or improved code.

The maintainers will follow this same procedure, rather than making direct commits to the main repo. Exceptions may be made for extremely minor changes, such as fixing documentation typos.

We modeled many of our standards and workflows on the [``pandas``](https://github.com/pydata/pandas) project. Most of the information in the [``pandas`` wiki](https://github.com/pydata/pandas/wiki) applies here as well. It has a lot of great pages including [git workflows](https://github.com/pydata/pandas/wiki/Git-Workflows) for [Contributing](https://github.com/pydata/pandas/wiki/Contributing), [documentation](https://github.com/pydata/pandas/wiki/Documenting-new-features-and-bug-fixes), and a [FAQ](https://github.com/pydata/pandas/wiki/Pandas-Development-FAQ).

Releases
--------
For now, see the pandas [Release Checklist](https://github.com/pydata/pandas/wiki/Release-Checklist).

This wiki
---------
If this wiki is unclear, help us improve it! Consider looking at [IPython](https://github.com/ipython/ipython/wiki/Dev:-Index), [pandas](https://github.com/pydata/pandas/wiki), and [Sandia-Labs/PVLIB_Python#33](https://github.com/Sandia-Labs/PVLIB_Python/issues/33) for inspiration.