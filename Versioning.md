There are three steps when and where to version:

Please discuss new versions with the core developers. 

- add version to top level init.py (the standard for python projects)
- add a corresponding tag to git
- have a separate file version. 
Every time old files are still readable with a new NuRadioReco version. Then file version remains constant but the NuRadioReco version goes up. However, if the file version is changed, one should also make a new NuRadioReco version.
