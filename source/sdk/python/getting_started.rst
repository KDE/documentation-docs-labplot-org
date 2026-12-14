Getting Started
===================

############
Platform Support
############

The Python SDK (``pylabplot`` module) is available on **Linux** and **macOS**. It is currently **not available on Windows** due to technical limitations with Windows DLL architecture.

.. important::
   If you are on Windows and want to use Python with LabPlot, you can use **Python Scripting within the application** (see :ref:`scripting`), which is fully supported. The limitation only affects using ``pylabplot`` from external Python scripts.

############
Installation
############

The LabPlot Python SDK is included with a LabPlot installation. Please refer to the official LabPlot `website <https://labplot.org/pages/download/>`_ for how to get a LabPlot installation for your respective system.

#####
Usage
#####

The LabPlot Python SDK provides a Python module `pylabplot` which is wrapper to the internal C++ classes that are made available as part of the public API in the SDK. This module needs to be imported in your Python scripts to get the access to LabPlot's functionality. The snippet below imports all components from this module:

 .. code-block:: python

    from pylabplot import *

Alternatively, separate components can be imported as needed:

 .. code-block:: python

    from pylabplot import Worksheet, Spreadsheet, CartesianPlot
    # etc.

