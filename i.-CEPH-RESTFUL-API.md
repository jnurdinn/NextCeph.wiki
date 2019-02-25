RESTful plugin offers the REST API access to the status of the cluster over an SSL-secured connection.

## Launch Plugin
The restful module can be enabled by using:
```
# ceph mgr module enable restful
```

All connections to restful are secured with SSL. You can generate a self-signed certificate with the command:
```
# ceph restful create-self-signed-cert
```

## Specify IP and Port
