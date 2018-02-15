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
## 2. Communication error with Jack-Server
```
Error Signature :
Jack server already installed in "/home/username/.jack-server"
Communication error with Jack server (77), try 'jack-diagnose' or see Jack server log
Failed to contact Jack server: Problem reading /home/username/.jack-server/server.pem. Try 'jack-diagnose'
Failed to contact Jack server: Problem reading /home/username/.jack-server/server.pem. Try 'jack-diagnose'

Root-Cause :
- This issue will be seen only a server where there are multiple users.
- By default, the Jack server is mono-user and can be used by only one user on a computer. 
- To support additional users, select different port numbers for each user and adjust SERVER_NB_COMPILE accordingly. 
- You can also disable the Jack server by setting SERVER=false in $HOME/.jack.
- More on Jack : https://source.android.com/setup/jack

```
