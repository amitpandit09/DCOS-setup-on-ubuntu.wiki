Before you begin, make sure you are ready with the network setup in order to have connections in between the virtual machines and the public world. Please find the below steps you need to do to achieve the same.

You need to configure two interfaces.

1. Private network
2. Public network

Snapshot of network interfaces is below

![](https://github.com/amitpandit09/DCOS-setup-on-ubuntu/blob/master/networkinterfaces.PNG)

Example :  Below is the snapshot of settings for private network

![](https://github.com/amitpandit09/DCOS-setup-on-ubuntu/blob/master/privateinterafces.PNG)

Example : Below is the snapshot of settings for public network

![](https://github.com/amitpandit09/DCOS-setup-on-ubuntu/blob/master/publicInterface.PNG)

Validate like below if the changes are reflected.

![](https://github.com/amitpandit09/DCOS-setup-on-ubuntu/blob/master/networkvalidation.PNG)

Similarly, this was for one node. You have to make sure you do the same network setup for other two nodes as well.
Just change the IP address of the respective node.

Once you have validated that you are able to ping in between the nodes using private node, you could proceed for [next](https://github.com/amitpandit09/DCOS-setup-on-ubuntu/wiki/Configure-bootstrap-node) step.