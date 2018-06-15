We estimate the resolution of the reconstruction by calculating the correlation coefficient, ```CC∗```, whose value can be estimated from another correlation coefficient, ```CC_1/2```, as pointed out by [Karplus & Diederichs (2012)](http://science.sciencemag.org/content/336/6084/1030.long).
Moving to the directory, ```cal-CC```, we execute the command
```
python split-data.py > run.log &
```
to separate the data frames into two halves and generate the corresponding two configuration files, ```config-A.ini``` and ```config-B.ini```, in the working directory.
Independent reconstructions using the two halves of the data frames are completed by repeating the procedures in [EMC reconstruction](https://github.com/tl578/EMC-for-SMX/wiki/EMC-reconstruction), with the argument, ```config.ini```, replaced by either ```config-A.ini``` or ```config-B.ini```.
After completing the two independent reconstructions, we move back to the directory, ```cal-CC```, and calculate the correlation coefficient, ```CC∗```, by executing the command
```
python cal-CC.py
```
The resolution is conventionally determined by the spatial frequency magnitude where ```CC*``` drops to 0.5.