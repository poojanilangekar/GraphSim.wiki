# Getting started with GraphSim

Once you have [downloaded GraphSim](https://github.com/poojanilangekar/GraphSim#download-graphsim), the following steps will help you set up and run GraphSim on your cluster:

1. Installing dependencies
2. Configuring nodes
3. Understanding file formats
4. make & sync
5. Understanding the parameters 

## Installing dependencies 

###g++ (>= 4.8)

If you don't have g++ 4.8 or higher installed on your machines, install it as follows:
     
```
     sudo add-apt-repository -y ppa:ubuntu-toolchain-r/test
     sudo apt-get update -y
     sudo apt-get install -y g++-4.8
     sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-4.8 50
```
###MPICH (>= 3.4)

If you do not have [MPICH-3.1](http://www.mpich.org/) installed on the cluster, you will have to ensure password-less ssh access among all the nodes on the cluster. [Here is a guide to help you out.](http://www.drugdesign.gr/blog/how-to-setup-passwordless-ssh-access-between-nodes-in-a-cluster)

Once the passwordless ssh has been established, you can follow these steps to install MPICH on each of the nodes on your cluster. 

```
     wget http://www.mpich.org/static/downloads/3.1.4/mpich-3.1.4.tar.gz
     tar -xzf mpich-3.1.4.tar.gz
     cd mpich-3.1.4/
     ./configure --prefix=/usr/local/mpich --disable-fortran  
     sudo make install
```

You can use any other path for the prefix as long as you ensure that the same path is used on all the nodes of the cluster. Add the following lines to the `~/.bashrc` file: 
```
     export MPICH_HOME=/usr/local/mpich
     export PATH=$PATH:$MPICH_HOME/bin
```

###zlib

Use the following command to install the [zlib](http://www.zlib.net/) compression library:
``` sudo apt-get install zlib1g-dev```

###Thread Building Blocks

[Intel's TBB](https://www.threadingbuildingblocks.org/) library can be installed using:
``` sudo apt-get install libtbb-dev```


