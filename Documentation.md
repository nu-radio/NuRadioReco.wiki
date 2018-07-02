# How to document the software
All parts of the software are documented in the source code using python doc strings. A human readable documentation can then be generated using sphinx. We use the _numpy_ docstring syntax (https://numpydoc.readthedocs.io/en/latest/format.html). 

## how to generate the documentation
just execute `make html` in the _autodoc_ folder. Please note that the folder that contains _ARIANNAreco_ needs to be in you `PYTHONPATH` environment variable. The generated documentation is then available in _autodoc/_build/html/index.html_.