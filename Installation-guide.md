Requirements
------------

* [Vagrant](http://www.vagrantup.com/) and [Virtualbox](https://www.virtualbox.org/)
* Linux or OSX based host system (We require NFS, so don't support Windows)
* [Vagrant cachier plugin](https://github.com/fgrehm/vagrant-cachier#installation)
* [Lots of free RAM](http://lmgtfy.com/?q=computer+memory+upgrade)


Installation
------------

Clone the repo to a directory of your choosing:

    git clone git@github.com:computerminds/parrot.git

And then `cd` into that directory and run `vagrant up`:

    cd parrot;vagrant up

Vagrant should then download the correct base box, set up the box and then run puppet to pull in all the config, you may need to enter your administrator password to fully set up the NFS shares.

Go grab a coffee or play some table football, as the downloads and setup will take a little while.

You may need to reload the VM to make sure that everything is up correctly, run:

    vagrant reload

To do so.