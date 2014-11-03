## Prerequisites
* Windows/Mac/Linux
* Python 2.7
  * Limited testing done on python 2.6 - may work on other versions, but untested.
* Web Server (Apache, Lighttpd, etc)
  * A CherryPy server can be used by directly running main.py, but is not recommended for production.
* MySQL Server
  * Any servers under the same family (such as MariaDB) should also work.

## Python Packages
The recommended way to install packages is using [setuptools/easy_install](https://pypi.python.org/pypi/setuptools). Same architecture as installed python version (x32/x64) is required. For Windows users, many binaries are available [here](http://www.lfd.uci.edu/~gohlke/pythonlibs/).
* web.py
  * See integration instructions [here](http://webpy.org/install) if not using default CherryPy server.
* Mysql-python
  * Used to query MySQL server.
* scikit-learn
  * The main framework used for the simulations/calculations.
  * May require dependencies:
     * numpy
     * scipy
     * matplotlib
     * setuptools
     * [libatlas](http://math-atlas.sourceforge.net/)

For testing and development:
* pydot
  * A framework to visualize graphs, used in the development of the simulator.
  * Requires dependencies:
     * pyparsing (v1.5.7)
     * [Graphviz](http://www.graphviz.org/)
* py.test
  * To automatically search for and execute tests.
* mock
  * Used to mock objects for testing.

## Installation
1. Clone the master branch.
2. Create a new database, and create the appropriate tables from the [schema](https://github.com/mapto/sprks/blob/master/config/schema.sql).
3. Copy the [configuration file](https://github.com/mapto/sprks/blob/master/static/config/settings.py) to the root directory of the project (sprks/) as settings.py with the database settings set as required.
4. Change ownership of /sessions/ and /static/data/ directory so that server deamon has access to create and delete files in them.
5. Configure the web server (no need to do that for development - web.py runs its own server). Then run main.py to launch the inbuilt server, or run the web server of choice as configured during web.py setup. Currently the recommended way is to use apache2 and set up a dedicated `<VirtualHost>` for the simulation.