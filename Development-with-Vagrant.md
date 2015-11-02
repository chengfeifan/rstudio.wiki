RStudio includes a script for creating a virtual machine using [Vagrant](https://www.vagrantup.com/). This is a convenient way to get a fully functioning development environment running without touching your host machine or installing dependencies manually. Here's how to get it running:

### Install a virtual machine provider

Our VM provisioning script supports [VirtualBox](https://www.virtualbox.org/wiki/Downloads) on any operating system. If you're using Windows, you can get increased performance by using [Hyper-V](https://technet.microsoft.com/en-us/windowsserver/dd448604.aspx). 

### Install Vagrant

Download the [Vagrant installer](https://www.vagrantup.com/downloads.html) for your platform.

### Clone RStudio 

Using git, clone the RStudio repo into a directory on your disk.

### Start the VM

Inside the RStudio directory, run the command:

    vagrant up

Wait a while while dependencies are compiled and installed on the virtual machine.

# Building and Running

Once your virtual machine is up and running, you'll probably want to build RStudio. First, get an ssh prompt into the virtual machine:

    vagrant ssh

You'll find the RStudio sources mounted on `/rstudio`, and a folder `~/rstudio-build` configured CMake. To get an RStudio server running:

1. Build the UI (using Ant as described in [[RStudio Development]])
2. Build RStudio by running `make` in `~/rstudio-build`
3. Start the server; run `rserver-dev` in '~/rstudio/build`

By default, the server runs on port 8787, and this port is forwarded to your local machine. You can open RStudio server on your host by going to `http://localhost:8787/`.

You will be prompted to log in. Your username and password are both "vagrant". 

