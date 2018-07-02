Welcome to the NuRadioReco wiki!

# Dependencies
the NuRadioReco software requires the following packages

* radiotools (https://github.com/cg-laser/radiotools)
   * the path to radiotools needs to be added to the PYTHONPATH such that radiotools can be imported via `from radiotools import ...`
* tiny db (`pip install tinydb tinydb-serialization`)

* for direct sql access:
   * mysqldb (`pip install mysql-python`)
    
* for some debug plots we need 
   * peakutils (`pip install peakutils`)
* to generate the documentation from the source code
  * sphinx (http://www.sphinx-doc.org/en/master/) (`pip install Sphinx`)

# Useful stuff
* [[how to document the software |Documentation]]
* [[Eventbrowser |Eventbrowser]]
* overview of how time delays etc. are treated [[times|Times]]

