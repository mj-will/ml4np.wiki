* PYTHONPATH and other environment variables

  Variable must be set correctly in .cshrc/.bashrc. For np-phi required:

  `setenv PYTHONPATH "${CERN_ROOT}/lib:${ROOTSYS}/lib"`

  The other environment variables were already set correctly, but `LD_LIBRARY_PATH` may need setting in other cases.

  NOTE: If using [virtual environments](https://virtualenv.pypa.io/en/stable/) must specify `--python` flag for `python` in terminal. In particular, this varies form np-phi to npc16.

* Versions of Python and ROOT
  
  The current version of ROOT is compiled for Python2.7. Whereas Anaconda has been installed for Python3.*. Can import ROOT in Python2.7 but when trying to import ROOT with Python3 the following error is produced:
  ```
  Python 3.6.5 |Anaconda, Inc.| (default, Apr 29 2018, 16:14:
  [GCC 7.2.0] on linux
  Type "help", "copyright", "credits" or "license" for more information.
  >>> import ROOT
  Traceback (most recent call last):
    File "<stdin>", line 1, in <module>
    File "/mnt/share/cern_CentOS7/root/v6.12.04/lib/ROOT.py", line 24, in <module>
      import cppyy
    File "/mnt/share/cern_CentOS7/root/v6.12.04/lib/cppyy.py", line 61, in <module>
      import libPyROOT as _backend
  ImportError: dynamic module does not define module export function (PyInit_libPyROOT)
  ```
  This [post](https://root-forum.cern.ch/t/pyroot-import-error-pyinit-libpyroot/16263) on the PyRoot forum verifies this error is caused by ROOT being compiled for Python2 

* ROOT not built with pyTMVA

  When trying to run the provided Keras scripts encounter the error:

  ```
  Traceback (most recent call last):
  File "ClassificationKeras.py", line 15, in <module>
    TMVA.PyMethodBase.PyInitialize()
  AttributeError: type object 'TMVA' has no attribute 'PyMethodBase'
  ```
  PyROOT forums [post](https://root-forum.cern.ch/t/tmva-has-no-attribute-pymethodbase/25105) point to ROOT not having PyTMVA enabled, possibly caused by Numpy not being installed when it was built.

* Missing packages on NP-Phi

  Can't open jupyter notebook from terminal or from Anaconda. get the following error:
  ```
  Gtk-Message: Failed to load module "pk-gtk-module"
  Gtk-Message: Failed to load module "canberra-gtk-module"
  ```
  Can open jupyter on NPC16.

* Conda enviroments

  With current setup get issues when trying to activate environments using `conda activate <enviroment>`. The error produced is as follows:

  ```
  ```

