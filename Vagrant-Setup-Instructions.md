If you don't want to install all the MultiDasher packages and programs on your system, we recommend you either use a cloud Ubuntu instance (we use DigitalOcean), or run a virtual Ubuntu 18.04 environment on your machine using VirtualBox and Vagrant. To do the latter, follow these steps:

1. Install VirtualBox. This requires Ubuntu's multiverse repository (Software & Updates, first tab, fourth checkbox) to be enabled.

        $ sudo apt-get install virtualbox

2. Install Vagrant

        $ sudo apt-get install vagrant

3. Set up an Ubuntu vagrant instance (the first time you run this, it may take some time as all the relevant files and images download):

        $ cd ~/ && mkdir vagrant
        $ cd ~/vagrant
        $ vagrant init generic/ubuntu1804
        $ sed -i 's/# config.vm.network "forwarded_port", guest: 80, host: 8080/config.vm.network "forwarded_port", guest: 80, host: 8080/' Vagrantfile

You should now have all the required bits and pieces to run a virtual Ubuntu 18.04 server in headless mode on your machine.

Start your virtual box and ssh into it using the following:

        $ vagrant up
        $ vagrant ssh

(Stop the virtual machine with `vagrant halt`.)

From here you can add the default Ubuntu repositories and clone MultiDasher into your new virtual box, as follows:

        vagrant@ubuntu-xenial:~$ git clone https://github.com/Chainfrog-dev/multidasher.git

Then run the installer, as detailed in the README.md document.

When you want to stop Multidasher, exit the vagrant shell, and then enter `vagrant halt`.

## Helpful hints

* if you vagrant box gets stuck, often `vboxmanage startvm <vm-uuid> --type emergencystop` is a solution.

* copy files from your local machine to your vagrant image using `cat myfile.txt | vagrant ssh -c 'cat - > myfile.txt'`
