# OMERO.biobank installation guide

## Software dependencies

### Common dependencies

* OMERO Python libraries (with compiled custom models). Check out the Server installation guide for a complete walkthrough on how to build OMERO server with custom models. After installation, add the Python libraries  to your PYTHONPATH:
<pre>
export PYTHONPATH="${OMERO_HOME}/dist/lib/python:${PYTHONPATH}"
</pre>
* [Ice](http://www.zeroc.com) 3.3 or 3.4 Python libraries. 
 **NOTE: all clients must use the same Ice version as the server**
* [biodoop-core](https://github.com/crs4/biodoop-core)
* [Numpy](http://www.numpy.org)

### With Neo4j and RabbitMQ ENABLED
 
 * [pika](http://pika.readthedocs.org) 0.9.12
<pre>
pip install pika==0.9.12
</pre>

 * [bulbs](http://bulbflow.com) >= 0.3
<pre>
pip install bulbs
</pre>

 * [voluptuous](https://pypi.python.org/pypi/voluptuous) >= 0.7.1
<pre>
pip install voluptuous
</pre>

### With Neo4j and RabbitMQ DISABLED

 * [pygraph](https://code.google.com/p/python-graph) >= 1.8.0
<pre>
easy_install python-graph-core
</pre>


## Configuration

Configuration parameters related to Neo4j and RabbitMQ must be retrieved from the OMERO server:

<pre>
${BIOBANK_REPO}/utils/build_configuration -H ${OMERO_HOST} -U ${OMERO_USER} -P ${OMERO_PASSWD} --python
</pre>

where:

* `${OMERO_USER}` must be a user with admin privileges in the OMERO server
* the `--python` flag sets the `${BIOBANK_REPO}/bl/vl/kb/config.py` as output for the script: in this way, Neo4j and RabbitMQ config values will be installed while installing the libraries.

If you want to interact with more than one OMERO server, use `--profile` instead of `--python`: the script will produce an `${OMERO_HOST}.profile` file that can be sourced to load config values as environment variables.

## Installation

System-wide:

<pre>
sudo ${BIOBANK_REPO}/setup.py install
</pre>

Local (i.e., into `~/.local/lib/python2.7/site-packages`):

<pre>
${BIOBANK_REPO}/setup.py install --user
</pre>