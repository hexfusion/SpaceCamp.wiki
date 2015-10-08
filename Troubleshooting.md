### Fleet
***fleetctl shows only a single node:*** check to make sure that the /etc/machine_id is unique for each container.  to generate a new one ```openssl rand -hex 16``` https://github.com/coreos/fleet/issues/1181

***can't ssh using fleetctl ssh uuid:*** fleet defaults to user 'core' use another user ```fleetctl --ssh-username=foo``` 