# How to document the software
All parts of the software are documented in the source code using python docstrings. Human-Readable documentation can then be generated using Sphinx. We use the _numpy_ docstring syntax (https://numpydoc.readthedocs.io/en/latest/format.html). 

## how to generate the documentation
just execute `make html` in the _autodoc_ folder. Please note that the folder that contains _NuRadioReco_ needs to be in you `PYTHONPATH` environment variable. The generated documentation is then available in _autodoc/_build/html/index.html_.

# How to version the software
There is a separate version for the software and the file format.
The version of the software is defined at top level init.py (standard for python projects):
* the version is 1.0 in increments of .1 for everything that changes physics behavior (no documentation changes, no cosmetics, etc.)
* a tag on git should be added for every increment

The file version is defined in NuRadioRecoio.py
* There are major versions that break backwards compatibility and minor increments for paramter changes. 

Every time old files are still readable with a new NuRadioReco version. Then file version remains constant but the NuRadioReco version goes up. However, if the file version is changed, one should also make a new NuRadioReco version. 
