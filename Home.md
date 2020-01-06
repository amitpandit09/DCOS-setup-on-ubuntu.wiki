# Welcome to the DCOS-setup-on-ubuntu 16.04 !
Lets begin,

## Provision three virtual machines with below configurations.

* Boostrap Node - 30GB space
* Master Node - 30GB space
* Agent Node - 10GB space

You could start with below steps.

* Very first thing you should do is to make the [network](https://github.com/amitpandit09/DCOS-setup-on-ubuntu/wiki/Network-Configuration) ready for the setup.
* Complete the [initial](https://github.com/amitpandit09/DCOS-setup-on-ubuntu/wiki/Initial-setup-for-DCOS) setup for all the three machines.
* Configure the [boostrap](https://github.com/amitpandit09/DCOS-setup-on-ubuntu/wiki/Configure-bootstrap-node) node
* Configure the [master](https://github.com/amitpandit09/DCOS-setup-on-ubuntu/wiki/Configure-master-node) node

* Once after above setup has been completed, you could access the following things

1.Monitor Exhibitor and wait for it to converge at http://<master-ip>:8181/exhibitor/v1/ui/index.html

2.Launch the DC/OS web interface at: http://<master-node-public-ip>/

In case of issues, please do check the [troubleshooting](https://github.com/amitpandit09/DCOS-setup-on-ubuntu/wiki/Troubleshooting-issues-while-installing-DCOS-on-ubuntu-16.04) page.

* Configure the [agent](https://github.com/amitpandit09/DCOS-setup-on-ubuntu/wiki/Configure-agent-node) node

Issue raised in JIRA with mesos team - > https://jira.mesosphere.com/browse/DCOS_OSS-4715