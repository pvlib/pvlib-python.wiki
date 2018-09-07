This wiki has notes on how to release new versions of pvlib-python.

Release candidate
-----------------
The pvlib test suite contains a decorator that will cause tests to fail if deprecated features are not removed past a specified version. 
1. Make a release candidate tag (e.g. ``git tag v0.6.0rc1``)
2. Run the test suite. Remove any features that correspond to tests that failed due to pvlibDeprecationWarnings. Repeat process with a new tag.
2. Optional: push the release candidate tag to GitHub
2. Optional: upload the release candidate to PyPI.

Finalize version
----------------
1. Update release date on the what's new page.
2. Commit the changes and ``git push``
2. Create a git tag (e.g. ``git tag v0.3.1``) and push it (``git push --tags``)

Upload to PyPI
--------------
From the root pvlib-python directory:

1. Build a source distribution ``python setup.py sdist``
2. Build wheels ``python setup.py bdist_wheel --universal``
2. Upload to PyPI ``twine upload dist/*`` [as described by the PyPA](http://python-packaging-user-guide.readthedocs.org/en/latest/distributing/#upload-your-distributions).

The package is now installable with ``pip install pvlib``. Test it!

Upload to Anaconda.org
----------------------
1. In a non-pvlib directory, ``conda skeleton pypi pvlib``
2. Build the package for your system type for multiple Python versions. Depending on the state of the disaster that is conda-build, try ``conda build --py 2.7 --py 3.4 --py 3.5 --py 3.6 pvlib/`` or ``conda-build-all pvlib --matrix-condition "python >2.6" --matrix-max-n-minor-versions=3`` (As of 2015-02-18, ``conda build`` does not work with multiple versions, and ``conda-build-all`` requires ``conda 4.2.*``)
2. Convert the build to other system types (for all Python versions) with something like: ``conda convert --platform all /Users/holmgren/miniconda3/conda-bld/osx-64/pvlib-0.4.4-py* --output-dir outputdir/`` (change the pvlib version)
2. Upload to Anaconda.org: ``binstar upload -u pvlib outputdir/*/*.bz2`` (double check that all platforms are in ``outputdir``. you may need to do a second upload similar to ``binstar upload -u pvlib ~/miniconda3/conda-bld/osx-64/pvlib-0.5*.bz2``)

The package is now installable with ``conda install -c http://conda.anaconda.org/pvlib pvlib``

Test it:

1. ``conda create -n pvlibreltest python=2.7 pvlib -c pvlib``
2. ``source activate pvlibreltest``
2. ``python -c 'import pvlib'``
2. ``source activate root``
2. ``conda env remove -n pvlibreltest``
2. ``conda create -n pvlibreltest python=3.5 pvlib -c pvlib``
2. ``source activate pvlibreltest``
2. ``python -c 'import pvlib'``

Then test it on another kind of operating system.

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