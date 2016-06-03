1.     Create 4 instances in P2C(http://srg.ics.uplb.edu.ph/projects/peak-two-cloud/peak-two-cloud-resources/user-guide). 
       masternode, slavenode1, slavenode2, slavenode3
2.     Edit all the /etc/hosts with all the ip-addresses of each instance
3.     Extract hadoop-2.7.2 in /usr/local/hadoop for Masternode, and Slavenodes
4.     make ssh passwordless for each instance
5.     put into .bashrc the bin path of hadoop
6.     Configure Hadoop config files: follow instructions from : http://chaalpritam.blogspot.com/2015/05/hadoop-270-single-node-cluster-setup-on.html