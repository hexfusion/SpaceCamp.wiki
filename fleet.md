* clone repo
* build-aci 0.11.2
* make sure etcd is running
* sudo rkt --insecure-skip-verify run --inherit-env --volume machine-id,kind=host,source=/etc/machine-id --volume dbus-socket,kind=host,source=/run/dbus/system_bus_socket --volume fleet-units,kind=host,source=/run/fleet/units --volume etc-fleet,kind=host,source=/etc/fleet fleetd-0.11.2.aci
* sudo systemctl start fleet ( coreos only)