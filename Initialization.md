Here we download the test dataset and the source code of the analysis package, and set up the environment for data processing.

The data is deposited on the Coherent X-ray Imaging Data Bank (CXIDB) and can be downloaded from the website
```
http://cxidb.org/data/82/raw-data
```
to the hard drive of a local computer cluster.

The source code can be downloaded by the command:
```
git clone git@github.com:tl578/EMC-for-SMX.git
```
This creates ```EMC-for-SMX```, the working directory for the intensity reconstruction.

After moving to ```EMC-for-SMX```, the initialization step is completed by executing the command:
```
python init-recon.py [reduced-data-dir]
```
This command updates the configuration file, ```config.ini```, and creates a soft link to ```[reduced-data-dir]/Data```.
Here ```[reduced-data-dir]``` represents the directory that will be used to store the reduced data on your local computer cluster.
For the test dataset used in our demonstration, the resulting reduced data size is about 400 GB.