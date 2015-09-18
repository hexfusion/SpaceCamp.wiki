1) **etcd clusters**: The first step in the process will be setting up the etcd cluster.  To do this we need to define a few specs to allow the cluster to talk to each other.  To do this using CoreOS this is no problem using the cloud-config but as many developers may not want to deploy CoreOs we will allow etcd instances to be any OS.  For this example we will use Debian Jessie.
* with the os extracted to root_fs folder we will tokenize a few files then build the aci file with these details baked in.
  * etcd unit files.  etcd.service needs to be added to the host server along with a tokenized environment file.  The environment file contains all of the details of the cluster needed to get it up and running.  To do this we define the proper folder structure for the service.  example ```/etc/systemd/system/etcd.service.d/local.conf```  Here we define some of the env values.

```
# Override file for etcd Upstart script providing some environment variables
env ETCD_INITIAL_CLUSTER="etcd-01=http://192.168.101.101:2380,etcd-02=http://192.168.101.102:2380,etcd-03=http://192.168.101.103:2380"
env ETCD_INITIAL_CLUSTER_STATE="new"
env ETCD_INITIAL_CLUSTER_TOKEN="etcd-cluster-01"
env ETCD_INITIAL_ADVERTISE_PEER_URLS="http://192.168.101.101:2380"
env ETCD_DATA_DIR="/var/etcd"
env ETCD_LISTEN_PEER_URLS="http://192.168.101.101:2380"
env ETCD_LISTEN_CLIENT_URLS="http://192.168.101.101:2379"
env ETCD_ADVERTISE_CLIENT_URLS="http://192.168.101.101:2379"
env ETCD_NAME="etcd-01"
```

2) **Fleet**: Using the same concept as above we need to setup fleet.