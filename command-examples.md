# systemd-nspawn

* connect using networkd config in container:
  * ```sudo /usr/bin/systemd-nspawn --network-bridge=br0 -D myimage -b```

# skydns/etcd
* add a dns record etcd01.spacecamp.local to  address 192.168.8.114:
  * ```etcdctl set /skydns/local/spacecamp/etcd01 '{"host":"192.168.8.114","port":2379}'```