UPDATE: System now stable and so all functionality working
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

  UPDATE: System now has Anaconda 2 and 3. Can change between each by changing environment variables in the `.cshrc` file.

* ROOT not built with pyTMVA

  When trying to run the provided Keras scripts encounter the error:

  ```
  Traceback (most recent call last):
  File "ClassificationKeras.py", line 15, in <module>
    TMVA.PyMethodBase.PyInitialize()
  AttributeError: type object 'TMVA' has no attribute 'PyMethodBase'
  ```
  PyROOT forums [post](https://root-forum.cern.ch/t/tmva-has-no-attribute-pymethodbase/25105) point to ROOT not having PyTMVA enabled, possibly caused by Numpy not being installed when it was built.

  This is also a problem when trying to use `TMVA::PyMethodBase::PyInitializer()`.

  UPDATE: Version 6.12.06 in `/cern/root` is built with python and PyTMVA enabled. The python path used was `/usr/bin/python`. There are macros in TMVA which require the python package [keras](https://keras.io/). Since ROOT will try to import from the python version used to build ROOT, keras and it's dependencies must be installed in this python. These were installed with root access using `pip` on default python environment on NP-Phi. In particular, keras requires [tensorflow](https://www.tensorflow.org/) (which can be difficult to install) or [theano](http://deeplearning.net/software/theano/), these have some dependencies which needed manually removing since they were installed with `yum` rather than `pip`.

* Missing packages on NP-Phi

  Can't open jupyter notebook from terminal or from Anaconda. get the following error:
  ```
  Gtk-Message: Failed to load module "pk-gtk-module"
  Gtk-Message: Failed to load module "canberra-gtk-module"
  ```
  Can open jupyter on NPC16.

  UDPATE: Can now open juypter notebook but error `Gtk-Message: Failed to load module "canberra-gtk-module"` still appears

* Jupyter for ROOT
  
  Need python package [metakernel](https://anaconda.org/conda-forge/metakernel) for stable ROOT kernel in jupyter.

  UPDATE: This does not consistently fix the issues with the ROOT kernel crashing.

* Conda enviroments

  With current setup get issues when trying to activate environments using `conda activate <enviroment>`. The error produced is as follows:

  ```
    CommandNotFoundError: Your shell has not been properly configured to use 'conda activate'.
  If your shell is Bash or a Bourne variant, enable conda for the current user with

      $ echo ". /home/clas12/anaconda2/etc/profile.d/conda.sh" >> ~/.bashrc

  or, for all users, enable conda with

      $ sudo ln -s /home/clas12/anaconda2/etc/profile.d/conda.sh /etc/profile.d/conda.sh

  The options above will permanently enable the 'conda' command, but they do NOT
  put conda's base (root) environment on PATH.  To do so, run

      $ conda activate

  in your terminal, or to put the base environment on PATH permanently, run

      $ echo "conda activate" >> ~/.bashrc

  Previous to conda 4.4, the recommended way to activate conda was to modify PATH in
  your ~/.bashrc file.  You should manually remove the line that looks like

      export PATH="/home/clas12/anaconda2/bin:$PATH"

  ^^^ The above line should NO LONGER be in your ~/.bashrc file! ^^^

  ```
  This can fixed by removing the aforementioned line `PATH="/home/clas12/anaconda2/bin:$PATH"` (equivalent in `.cshrc`) and replacing it with `source ${ANACONDASYS}/etc/profile.d/conda.csh`. <s>Though it is unclear if this might have some other consequences.</s> Removing the change to the `PATH` variable prevents the user from using the Anaconda-Navigator and other utilities. Leaving variable as is and adding the `source` seems to work.

  The alternate method for activating conda environments `source activate <enviroment>` fails with the error: `activate: No such file or directory.`. Presumably, this requires adding `activate` to the `.cshrc` file?

* Import order
 
 When using ROOT and keras in python, if either fails to load try swapping the import order. This seems to fix the problem in some cases.
