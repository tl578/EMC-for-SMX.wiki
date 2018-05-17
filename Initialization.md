Here we download the test dataset and the source code of our analysis package, and set up the environment for data processing.

The data can be downloaded from the Coherent X-ray Imaging Data Bank (CXIDB) using the command
```
wget [website link] -o data.log &
```
to the hard drive of a local computer cluster.

The source code can be downloaded by the command:
```
git clone git@github.com:tl578/EMC-for-SMX.git
```
This creates ```EMC-for-SMX```, the working directory for the intensity reconstruction.

After moving to ```EMC-for-SMX```, the initialization step is completed by executing the command:
```
python init-recon.py [metadata-dir]
```
Here ```[metadata-dir]``` represents the directory that will be used to store metadata on your local computer cluster.
For the test dataset used in our demonstration, the resulting metadata size is about 400 GB.