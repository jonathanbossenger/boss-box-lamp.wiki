## Requirements

In order to use Boss box, you will need to install the following software
1. [Vagrant](https://www.vagrantup.com/) (to manage the virtual boxes or servers)
1. [VirtualBox](https://www.virtualbox.org/wiki/Downloads) (to manage the virtualisation layer)

It is also recommended, but not required, to install the [Vagrant Hosts Updater](https://github.com/cogitatio/vagrant-hostsupdater) plugin.This will allow Vagrant to write the relevant hosts file record, mapping your virtual server ip address to a local domain name you specify, making it easier to browse to the local server.

## Installation

The easiest way to install Boss box on your machine is to add it to your local Vagrant box list via the following terminal command.

```vagrant box add jonathanbossenger/boss-box```

Now every time you set up a new instance of Boss box for a web project, it will simply import the base box from your local box list.

The initial box download is around 900mb at the time of this writing, so it could take up to half an hour depending on your internet connection.