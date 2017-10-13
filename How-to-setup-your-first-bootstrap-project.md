You start by setting up you bootstrap project. The [vagrant-bootstrap](https://github.com/johansyd/vagrant-bootstrap) project can be used as a skeleton for how you want to set things up. We recommend that you name your project *org-vagrant*. *"org"* being the name of your organization or user on github. This will work better when you run *The Rude Booter*.

the [.rude-booter.json](https://github.com/johansyd/vagrant-bootstrap/blob/master/.rude-booter.json) file define the source for your projects and the locations where they will be cloned.
The config also support running an installation script for each project. This can be used to streamline setting up the frontend for your projects. Any backend installation and provisioning is better done through vagrant.

In addition [vagrant_plugins](https://github.com/johansyd/vagrant-bootstrap/blob/master/vagrant_plugins) is the file where all the vagrant plugins will be defined. We will move this to [.rude-booter.json](https://github.com/johansyd/vagrant-bootstrap/blob/master/.rude-booter.json) in the future, but that is where they are now.

