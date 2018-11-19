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

### VNC vs X2Go

X2Go uses the NX protocol, and VNC the RFB protocol. This makes for different properties and advantages of each approach.

The VNC protocol is pixel based. This can make it a bit slow. One advantage is that it is widely used, and several available remote desktop products use this network protocol. This means that you may use any VNC viewer (client) to connect to a system that offers remote access with the VNC protocol.

The NX protocol (used by X2Go) has a better understanding of the underlying graphic layout than VNC (which is pixel-based). Therefore, it is often more efficient (faster).

In summary:

VNC:

1. inherent support of different platforms: you can install it on Unix and Windows servers
2. is widely used, hence there is a large number of tools
3. is slow
4. is inherently insecure, it takes a bit more work to set up a secure connection

NX (X2Go):

1. is fast
2. easily integrates with security plugins
3. there are not many well-maintained servers and clients available (X2Go is one of the few)
4. Servers can only be installed on Unix servers, for Windows/Mac there are only clients (no servers)
5. On Mac computers, installation of the X2Go client is a bit more work than on Windows and Linux, and usage can also be a little slower.

### Using tensorflow

Please set environment variables in the notebook using os.environ. Do the following before initializing TensorFlow to limit TensorFlow to first GPU.

```
import os
os.environ["CUDA_VISIBLE_DEVICES"]="0"
config = tf.ConfigProto()
config.gpu_options.allow_growth = True 
session = tf.Session(config = config,..)
```
It specifies the GPU for tensorflow, AND DO NOT USE GPU USED BY OTHER! Otherwise you may get error like CUDA_ERROR_OUT_OF_MEMORY.

### Thank you


Then you can connect to the remote machine by doubling the profile.

Note that this connection only works if you are in the Fudan network.