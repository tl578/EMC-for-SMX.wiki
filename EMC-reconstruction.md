With the reduced data, we can proceed with the EMC reconstruction, which consists of two parts:
- [Low-resolution EMC reconstruction](#low-resolution-emc-reconstruction)
- [High-resolution EMC reconstruction](#high-resolution-emc-reconstruction)

The high-resolution reconstruction applies the [local update scheme](https://scripts.iucr.org/cgi-bin/paper?yr5017) of the EMC algorithm to speed up the reconstruction based on the results from the low-resolution reconstruction.
When the computational resource is not a concern, the high-resolution reconstruction can be skipped by using a
small ```res_cutoff``` (but no smaller than ```res_max```) in [Data reduction](https://github.com/tl578/EMC-for-SMX/wiki/Data-reduction) and only implementing the low-resolution reconstruction with the reduced data.


### Low-resolution EMC reconstruction


### High-resolution EMC reconstruction