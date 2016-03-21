This wiki has notes on how to release new versions of pvlib-python.

Finalize version
----------------
1. Remove ``dev`` from the version name.
2. Update release date on the what's new page.

Upload to PyPI
--------------
From the root pvlib-python directory:

1. Use [twine](https://github.com/pypa/twine) as described by the [PyPA](http://python-packaging-user-guide.readthedocs.org/en/latest/distributing/#upload-your-distributions).

The package is now installable with ``pip install pvlib`` Test it!

Upload to Anaconda.org
----------------------
1. In a non-pvlib directory, ``conda skeleton pypi pvlib``
2. Build the package for your system type for multiple Python versions: ``conda build --py 2.7 --py 3.3 --py 3.4 --py 3.5 pvlib/``
2. Convert the build to other system types (for all Python versions) with something similar to: ``conda convert --platform all /Users/holmgren/anaconda/conda-bld/osx-64/pvlib-0.1.0-py* --output-dir outputdir/``
2. Upload to Anaconda.org: ``binstar upload -u pvlib outputdir/*/*.bz2 --interactive``

The package is now installable with ``conda install -c http://conda.anaconda.org/pvlib pvlib``

Test it:

1. ``conda create -n pvlib030test python=2.7 pvlib -c pvlib``
2. ``source activate pvlib030test``
2. ``python -c 'import pvlib'``
2. ``source activate root``
2. ``conda env remove -n pvlib030test``
2. ``conda create -n pvlib030test python=3.5 pvlib -c pvlib``
2. ``source activate pvlib030test``
2. ``python -c 'import pvlib'``

Then test it on another kind of operating system.

Start new version
-----------------
2. Update Zenodo badge.
2. Add ``dev`` to the version name.