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
Configure where the IP and Port will be listened by typing these commands:
```
# ceph config set mgr mgr/restful/server_addr $IP
# ceph config set mgr mgr/restful/server_port $PORT
```
By default, restful will listen on port 8003.

## Create an Access User
Create a user for Self Signed Certificate usage:
```
# ceph restful create-key admin
79b51cd9-348e-4822-92e0-25dfec5221b4
```
Keep this user and password for later use.

## Verification
After the restful plugin is launched, verify through a browser and input the recently made user and password for basic auth:
```
https://10.10.2.100:9005/

{
    "api_version": 1,
    "auth": "Use \"ceph restful create-key <key>\" to create a key pair, pass it as HTTP Basic auth to authenticate",
    "doc": "See /doc endpoint",
    "info": "Ceph Manager RESTful API server"
}
```

You can also use this python call to test restful connection:
```
#! /usr/bin/env python3

import requests

r = requests.get('https://10.10.2.100:9005/doc',verify=False, auth=('user','79b51cd9-348e-4822-92e0-25dfec5221b4'))
print(r.json())
```

Here's a note :
```
node ls -> list all nodes in cluster
fsid -> cluster uuid

{
    "mon": {
        "node1": [
            "node1"
        ],
        "node2": [
            "node2"
        ],
        "node3": [
            "node3"
        ]
    },
    "osd": {
        "node1": [
            3,
            4,
            5
        ],
        "node2": [
            6,
            7,
            9
        ],
        "node3": [
            0,
            1,
            2
        ]
    },
    "mds": {},
    "mgr": {
        "node1": [
            "node1"
        ]
    }
}
object(stdClass)#3487 (9) {
  ["failed"]=>
  array(0) {
  }
  ["finished"]=>
  array(1) {
    [0]=>
    object(stdClass)#3489 (3) {
      ["command"]=>
      string(7) "node ls"
      ["outb"]=>
      string(497) "{
    "mon": {
        "node1": [
            "node1"
        ],
        "node2": [
            "node2"
        ],
        "node3": [
            "node3"
        ]
    },
    "osd": {
        "node1": [
            3,
            4,
            5
        ],
        "node2": [
            6,
            7,
            9
        ],
        "node3": [
            0,
            1,
            2
        ]
    },
    "mds": {},
    "mgr": {
        "node1": [
            "node1"
        ]
    }
}
"
      ["outs"]=>
      string(0) ""
    }
  }
  ["has_failed"]=>
  bool(false)
  ["id"]=>
  string(15) "139903452499216"
  ["is_finished"]=>
  bool(true)
  ["is_waiting"]=>
  bool(false)
  ["running"]=>
  array(0) {
  }
  ["state"]=>
  string(7) "success"
  ["waiting"]=>
  array(0) {
  }
}
```