#### Errors faced while building the Android Nougat 7.1.2 source code

## 1. Heap Size issue
```
Error Signature :
Try increasing heap size with java option '-Xmx<size>'
Warning: This may have produced partial or corrupted output.
ninja: build stopped: subcommand failed.
make: *** [ninja_wrapper] Error 1

Root-Cause :
This issue is seen because of insufficient memory i.e RAM

Solution :
- We faced this issue consistently on a ubuntu machine (with 4 GB RAM). 
- There a couple of workarounds that can be done to increase the RAM projection as stated in many android forums. However, none of them worked for us. 
- Google recommends to use a machine with at least 16 GB RAM. 
- We migrated to an ubuntu server with a RAM capacity of 64 GB with which this issue was not seen

```

