# How to ssh into tapas

You can always ssh into tapas with a normal ssh command, but with the right
options you can enable file sharing and jupyterhub forwarding as well.

This works because ssh can perform what is called "porf forwarding" in which a
port (e.g. for the JupyterHub server) is forwarded from the host machine (tapas)
to the client machine (your laptop) such that when you connect to that port on
your laptop, it is as if you have connected to that port on tapas.

In particular, tapas only accepts connections on port 22 (the ssh port), so if
you want to use the jupyterhub server or samba file sharing, you will have to
use port forwarding.


## Using port-forwarding via ssh

Port forwarding is easy; you just need to add an option to your ssh command:

```
ssh -L 8000:localhost:8000 nben@tapas.nben.net
```

The above command opens the port 8000 on your local machine and forwards any
connection you make to it over to the port 8000 on tapas. Note that the two port
numbers don't need to be the same.

You can additionally avoid having to type out the entire ssh command above by
editing your `~/.ssh/config` file. **This file should be edited on your local
machine, not on tapas.** It will configure how you connect to tapas. To make an
ssh alias for tapas, you should enter the following into your `~/.ssh/config`
file. If the file already exists, just append to it. (Make sure to change
USERNAME to your own username on tapas.)

```
Host tapas
     HostName tapas.nben.net
     User USERNAME
     LocalForward 8000 localhost:8000
```

With this in your ssh config file, you should be able to log into tapas with all
the relevant ports forwarded with just the command `ssh tapas`.


## Connecting to JupyterHub over a forwarded port

If you used the command or configuration listed above, in which local port 8000 is
forwarded to tapas port 8000, then you will be able to reach JupyterHub by
visiting `http://localhost:8000` in a browser whenever (but only whenever) your your
ssh connection to tapas is open. If you used a port other than 8000 (such as 8888)
then you will need to add a colon then the port number to the web address (such
as `http://localhost:8888`).


## Connecting to files on tapas

You can also use sshfs to connect to your home directory and the `/data`
directory on tapas. [This website](https://www.digitalocean.com/community/tutorials/how-to-use-sshfs-to-mount-remote-file-systems-over-ssh)
has instructions for doing this. There are likely other tools that support sshfs
than those in this website, however, so feel free to use whatever sshfs client
is convenient.
