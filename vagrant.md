## From vagrant tutorial
https://www.vagrantup.com/docs/getting-started/

* .vagrant folder contains the image to be used etc.

* Portforwarding
`config.vm.network :forwarded_port, guest: 80, host: 4567`

###Vagrant Chef
https://learn.chef.io/manage-a-node/ubuntu/get-a-node-to-bootstrap/

`$ vagrant box add ubuntu-14.04 http://opscode-vm-bento.s3.amazonaws.com/vagrant/virtualbox/opscode_ubuntu-14.04_chef-provisionerless.box`

