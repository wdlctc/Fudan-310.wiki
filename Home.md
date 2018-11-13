Welcome to the Fudan-310 wiki!
## Connecting

### Linux Servers
   
You should have access to any of our public servers from within the departmental network. For example

```
ssh 192.168.64.111
```

For Window machine, using Putty instead. You can find it in main page: https://github.com/wdlctc/Fudan-310/

### Using X2Go

You can create a virtual, local display on the remote server to which your software can run on. This is reliable, since everything runs locally on the build machine.

You need to first download X2Go client on your local machine:
https://wiki.x2go.org

The package is available on Windows, Linux and Mac.

After the installation, you have to create a local profile with the following steps:
1. Click `Session` -> `New session`.
2. Put the hostname of the remote server that you want to connect to, such as `192.168.64.111` as `Host`.
3. Put your userID as `Login`.
4. Select `XFCE` as `Session type`.
5. Click `OK`.

Then you can connect to the remote machine by doubling the profile.

Note that this connection only works if you are in the Fudan network.