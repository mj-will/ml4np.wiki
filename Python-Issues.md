* Different versions of python
  Differences in the versions of python invoked by `python`, `ipython`, `jupyter` and `python <script.py>` causing problems.

  Python vs python in script:

  Python:
  ```
  ['', 
  '/mnt/share/cern_CentOS7/root/v6.12.06/lib', 
  '/home/mikew/git_repos/ml4np/pyroot', 
  '/home/mikew/.conda/envs/keras/lib/python27.zip',
  '/home/mikew/.conda/envs/keras/lib/python2.7',
  '/home/mikew/.conda/envs/keras/lib/python2.7/plat-linux2',
  '/home/mikew/.conda/envs/keras/lib/python2.7/lib-tk',
  '/home/mikew/.conda/envs/keras/lib/python2.7/lib-old',
  '/home/mikew/.conda/envs/keras/lib/python2.7/lib-dynload', 
  '/home/mikew/.local/lib/python2.7/site-packages', 
  '/home/mikew/.conda/envs/keras/lib/python2.7/site-packages', 
  '/home/mikew/.conda/envs/keras/lib/python2.7/site-packages/Mako-1.0.7-py2.7.egg']
  ```
  Python with script:
  ```
  ['/home/mikew/git_repos/ml4np/pyroot', 
  '/mnt/share/cern_CentOS7/root/v6.12.06/lib',
  '/home/mikew/git_repos/ml4np/pyroot', 
  '/home/mikew/.conda/envs/keras/lib/python27.zip', 
  '/home/mikew/.conda/envs/keras/lib/python2.7', 
  '/home/mikew/.conda/envs/keras/lib/python2.7/plat-linux2', 
  '/home/mikew/.conda/envs/keras/lib/python2.7/lib-tk', 
  '/home/mikew/.conda/envs/keras/lib/python2.7/lib-old', '
  /home/mikew/.conda/envs/keras/lib/python2.7/lib-dynload', 
  '/home/mikew/.local/lib/python2.7/site-packages', 
  '/home/mikew/.conda/envs/keras/lib/python2.7/site-packages', 
  '/home/mikew/.conda/envs/keras/lib/python2.7/site-packages/Mako-1.0.7-py2.7.egg']
  ```

  Determined order of imports matters, must be:

  ```
  import keras
  from ROOT import TMVA
  ```