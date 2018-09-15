This wiki has notes on how to release new versions of pvlib-python.

Release candidate
-----------------
The pvlib test suite contains a decorator that will cause tests to fail if deprecated features are not removed past a specified version. 
1. Make a release candidate tag (e.g. ``git tag v0.6.0rc1``)
2. Run the test suite. Remove any features that correspond to tests that failed due to pvlibDeprecationWarnings. Repeat process with a new tag.
2. Push the release candidate tag to GitHub. TravisCI will upload to PyPI

Finalize version
----------------
1. Update release date on the what's new page.
2. Commit the changes
2. Push changes to pvlib/pvlib-python with e.g. ``git push upstream``
2. Create a git tag (e.g. ``git tag v0.3.1``)
2. Push the tag (``git push upstream --tags``)


Manual Upload to PyPI
---------------------
As of September 2018, TravisCI is configured to automatically push tagged commits to PyPI. So, manual upload should not usually be necessary for pvlib releases. But if you need to...

From the root pvlib-python directory:

1. Build a source distribution ``python setup.py sdist``
2. Build wheels ``python setup.py bdist_wheel --universal``
2. Upload to PyPI ``twine upload dist/*`` [as described by the PyPA](http://python-packaging-user-guide.readthedocs.org/en/latest/distributing/#upload-your-distributions).

The package is now installable with ``pip install pvlib``. Test it!


Upload to Anaconda.org
----------------------
1. In a non-pvlib directory, ``conda skeleton pypi pvlib``.
2. Add the following packages to ``pvlib/meta.yaml`` under both ``host`` and ``run``:     
    - scipy
    - pytables
    - numba
    - ephem
2. Build the package for the "noarch" system type (compatible with Linux, Mac, and Windows) and for multiple Python versions. ``conda build --py 2.7 --py 3.4 --py 3.5 --py 3.6 --py 3.7 pvlib/``
2. Upload to Anaconda.org: ``binstar upload -u pvlib ~/miniconda3/conda-bld/noarch/pvlib-0.6.0a2-py_0.tar.bz2``

The package is now installable with ``conda install -c pvlib pvlib``

Test it:

1. ``conda create -n pvlibreltest python=2.7 pvlib -c pvlib``
2. ``conda activate pvlibreltest``
2. ``python -c 'import pvlib'``
2. ``conda activate root``
2. ``conda env remove -n pvlibreltest``
2. ``conda create -n pvlibreltest python=3.5 pvlib -c pvlib``
2. ``conda activate pvlibreltest``
2. ``python -c 'import pvlib'``

Then test it on another kind of operating system, if possible.

Update conda-forge packages
---------------------------

1. Fork the [pvlib-python-feedstock](https://github.com/conda-forge/pvlib-python-feedstock).
2. Update the ``recipe/meta.yaml`` file with the new version and the md5 hash of the .tar.gz file.
2. Make a pull request with the update.
2. Merge the pull request (assuming the tests pass). 

If the tests don't pass, you probably need to rerender the feedstock with the latest version of conda-smithy.

Start new version
-----------------
1. Update Zenodo badge.