# Documentation Overview

## Where can I find the documentation?
The documentation is hostet at https://nu-radio.github.io/NuRadioReco/.

## How should I document my code?
All parts of the software are documented in the source code using python docstrings. Human-Readable documentation can then be generated using Sphinx. We use the _numpy_ docstring syntax (https://numpydoc.readthedocs.io/en/latest/format.html).

## I wrote a new module/framework/etc. How can I add it to the documentation?
The documentation is generated from the .rst files in the _autodoc_ folder. To add your module, go to the _autodoc_ folder and open the .rst file with the filename corresponding to where your module is. It contains a list of all its submodules. Just add your new module to this list, and the next time the documentation is generated, it will be included.

## How does the documentation actually work?
To generate the documentation from scratch, _sphinx-apidoc_ https://www.sphinx-doc.org/en/master/man/sphinx-apidoc.html is used.

The documentation uses the sphinx rtd theme, which has to be installed before generating the documentation html files (`pip install sphinx-rtd-theme`). Some custom css code is stored under _custom_scripts/styling.css_ .

The generated html documentation has to be pushed onto the gh-pages branch in order to be hosted on github. To set this up, follow this tutorial: https://daler.github.io/sphinxdoc-test/includeme.html


# How to version the software
There is a separate version for the software and the file format.
The version of the software is defined at top level init.py (standard for python projects):
* the version is 1.0 in increments of .1 for everything that changes physics behavior (no documentation changes, no cosmetics, etc.)
* a tag on git should be added for every increment

The file version is defined in NuRadioRecoio.py
* There are major versions that break backwards compatibility and minor increments for paramter changes. 

Every time old files are still readable with a new NuRadioReco version. Then file version remains constant but the NuRadioReco version goes up. However, if the file version is changed, one should also make a new NuRadioReco version. 
