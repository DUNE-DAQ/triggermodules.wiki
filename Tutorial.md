# Introduction
This tutorial should give an introduction to trigger algorithm developers how to set up the environment needed, make changed, compile, build and run the system

## Overview
![Overview DUNE DAQ](https://github.com/DUNE-DAQ/triggermodules/blob/master/doc/overview.png?raw=true)
`DUNE DAQ` consists of several **Modules** that themselfs consist of **Plugins**. In this tutorial, we will see how to create a **plugin** for the `triggermodules` module.

# Setting up the environment under dunedaq-v2.2.0
Detailed documentation can be found at
https://github.com/DUNE-DAQ/appfwk/wiki/Compiling-and-running-under-v2.2.0

## Environmental variables
We want to work with a specific tag/version, and within a specific working directory. In our example, we use:

`export VERSION=dunedaq-v2.2.0`

`export MYDIR=dunedaq`

## Setup `daq-buildtools`
Set up `daq-builtools` via your shell:
```Shell
git clone https://github.com/DUNE-DAQ/daq-buildtools.git -b $VERSION
source daq-buildtools/dbt-setup-env.sh
```
The expected answer is
```
Added /your/path/to/daq-buildtools/bin to PATH
Added /your/path/to/daq-buildtools/scripts to PATH
DBT setuptools loaded
```

## Setup working directory
```Shell
mkdir $MYDIR
cd $MYDIR
dbt-create.sh $VERSION
```
This may take a couple of minutes and will create your working area in the $MYDIR location.

## Setting up modules
DUNE DAQ consists of several mod- ules. The most important one is appfwk that provides the basic func- tionalities.
The data selection is based on two modules: `triggermodules` and `triggeralgs`.
The source code for the modules are located in `sourcecode`. Following commands can be run to check out all the required modules (`triggeralgs` has to be compiled before `triggermodules`):
```Shell
dbt-setup-build-environment
cd sourcecode
git clone https://github.com/DUNE-DAQ/triggeralgs.git
dbt-build.sh --install
MODULES="appfwk triggermodules cmdlib ers filecmd listrev restcmd"
for MODULE in $MODULES
do
git clone https://github.com/DUNE-DAQ/$MODULE.git
cd $MODULE
git fetch;git checkout $VERSION
cd ..
done
dbt-build.sh --install
```

You should now have a complete working environment!

# Example
In this tutorial, we will use
`$MYDIR/sourcecode/DAQDuneTrigger/Plugins/ TriggerPrimitiveFromFile.cpp` as an example. We reference to `$MYDIR/sourcecode/DAQDuneTrigger` as the usual folder, if not indicated otherwise.
It simply takes a (shorter) waveform from a `csv` (comma-separated values) file indicated by the user, formatted as follows:

| time_start | time_over_threshold | time_peak | channel | adc_integral | detid | type |
| --- | --- | --- | --- | --- | --- | --- |
| _value_, | _value_, | _value_, | _value_, | _value_, | _value_, | _value_, | _value_, |
| ... | | | | | | |
| ... | | | | | | |

# `moo`-based files
`moo` is a tool for code generation based on `schema` files using either `python` or `jsonnet`.
A complete `moo` documentation is available 
We want our module and our plugins to be configurable. 
Typically, we use three different kinds of `moo` source files in the `schema` folder of a module.

* the plugin schema
* the plugin make
* the app / command facility

We will give a short introductions to all of them. An exhaustive documentation from Brett is available [here](https://brettviren.github.io/moo/moo.html).

## `schema` file
A plugin requires a `schema` file if it should be configured. It defines which data format the configuration object follows. Let's have a look at the file `schema/test_schema.jsonnet`:

```cpp
local types = {
    pathname : s.string("Path", "path",
doc="File path, file name"),
    conf: s.record("Conf", [
        s.field("filename", self.pathname,
"/tmp/example.csv",
                doc="File name for trigger primitives"),
    ], doc="TriggerPrimitiveFromFile configuration"),
};
moo.oschema.sort_select(types, ns)
```

The `conf` defines the configuration objects, that includes `field`. There can be as many `field`s as required. In our case, we use the file name as a field, whose data type is defined in `pathname`.

This `schema` object can be called after compilation as a `nlohmann::json` object. Let's have a look inside `plugins/TriggerPrimitiveFromFile.cpp` how to get the configuration object:

```cpp
...
void TriggerPrimitiveFromFile::do_configure(
const nlohmann::json& config /*args*/)
{
 auto params = config.get<triggerprimitivefromfile::Conf>();
 filename = params.filename;
}
...
```
As you can see, the configuration object is passed as `config` and is gotten using `config.get<triggerprimitivefromfile::Conf>()`. Its members can be called individually.

### Compilation
The compilation is done using `moo` that was loaded by `daq-buildtools`. At some point, is will be automatically done by the `build` process at some point, but it requires manual compilation now.

The two commands run from `using for compilation are:
```Shell
moo -g ’/lang:ocpp.jsonnet’ -M schema -A path=dunedaq.DAQDuneTrigger.triggerprimitivefromfile -A ctxpath=dunedaq -A os=DAQDuneTriggers-TriggerPrimitiveFromFile-schema.jsonnet render omodel.jsonnet ostructs.hpp.j2 > plugins/Structs.hpp
moo -g ’/lang:ocpp.jsonnet’ -M schema -A path=dunedaq.DAQDuneTrigger.triggerprimitivefromfile -A ctxpath=dunedaq -A os=DAQDuneTriggers-TriggerPrimitiveFromFile-schema.jsonnet render omodel.jsonnet onljs.hpp.j2 > plugins/Nljs.hpp
```
For convenience, the output files have already been added to the repository.

## `make` file
The `moo` `make` file provides a simple method for generating the configuration object from the app. In our example, it looks like this:
```Cpp
{
    conf(filename) :: {
        filename: filename,
    },
}
```
The method takes `filename` as a variable and passes it to the object. This `moo` `make` file is distinct from the overall `daq-cmake` file.

## `app` file
The `app` file is the command facility passed to the DUNE DAQ application and therefore the main 