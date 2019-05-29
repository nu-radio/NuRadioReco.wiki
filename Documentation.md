# How to document the software
All parts of the software are documented in the source code using python docstrings. Human-Readable documentation can then be generated using Sphinx. We use the _numpy_ docstring syntax (https://numpydoc.readthedocs.io/en/latest/format.html). 

## how to generate the documentation
just execute `make html` in the _autodoc_ folder. Please note that the folder that contains _NuRadioReco_ needs to be in you `PYTHONPATH` environment variable. The generated documentation is then available in _autodoc/_build/html/index.html_.

# How to version the software
There is a separate version for the software and the file format.
The version of the software is defined at top level init.py (standard for python projects):
* the version is 1.0 in increments of .1 for everything that changes physics behavior (no documentation changes, no cosmetics, etc.)
* a tag on git should be added for every increment

The file version is defined in ???
* often the file version remains constant while the NuRadioReco version goes up. With this old files are still readable. If file version changes, it needs to be ensured that a new NuRadioReco version is made.

