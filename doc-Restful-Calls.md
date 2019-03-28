Here are all the Rest API Calls for Ceph MGR listed from https://localhost:8003/doc:

| _____URL_____ | __Method__ | ______Info______ |
|---------------|------------|------------------|
| /       | GET        | Show the basic information for the REST API. This includes values like api version or auth method.|
| /config/cluster   | GET | Show all cluster configuration options           |
| /config/cluster/{arg}   | GET | Show specific {arg} configuration option           |
| /config/osd   | GET | Show OSD configuration options           |
| /config/osd   | PATCH | Modify OSD configration options           |
| /crush/rule   | GET | Show crush rules           |
| /doc   | GET | Show documentation information           |
| /mon   | GET | Show the information for all the monitors           |
| /mon/{arg}   | GET | Show the information for the monitor name           |
| /osd   | GET | Show the information for all the OSDs           |
| /osd/{arg}   | GET | Show the information for the OSD id           |
| /osd/{arg}   | PATCH | Modify the state (up, in) of the OSD id or reweight it           |
| /osd/{arg}/command   | GET | Show all cluster configuration options.           |
| /osd/{arg}/command   | POST | Run the implemented command for the OSD id
| /pool   | GET | Show the information for all the pools           |
| /pool   | POST | Create a new pool, requires name and pg_num dict arguments           |
| /pool/{arg}   | GET | Show the information for the pool id           |
| /pool/{arg}   | DELETE | Remove the pool data for the pool id           |
| /pool/{arg}   | PATCH | Modify the information for the pool id           |
| /request   | GET | List all the available requests           |
| /request   | DELETE | Remove all the finished requests           |
| /request   | POST | Pass through method to create any request           |
| /request/{arg}   | GET | Show the information for the request id           |
| /request/{arg}   | DELETE | Remove the request id from the database           |
| /server   | GET | Show the information for all the servers           |
| /server/{arg}   | GET | Show the information for the server fqdn           |

GET method can be straightforward, but I'm going to add more info for PATCH, POST, and DELETE since they need some parameters formatted in JSON to call. Examples will be written in Python since it's much shorter than PHP.

## PATCH Calls
### Change OSD Config
In the Python interpreter, enter:
```
>> import requests
>> result = requests.patch('https://<ceph-mgr>:8003/config/osd', json={"<option>": <value>}, auth=("<user>", "<password>"))
>> print result.json()
```
Replace:
* {option} with the option to modify; ``pause``, ``noup``, ``nodown``, ``noout``, ``noin``, ``nobackfill``, ``norecover``, ``noscrub``, ``nodeep-scrub``
* {value} with ``true`` or ``false``

### Change OSD State
In the Python interpreter, enter:
```
>> import requests
>> result = requests.patch('https://<ceph-mgr>:8003/osd/<id>', json={"<state>": <value>}, auth=("<user>", "<password>"))
>> print result.json()
```
Replace :
* {state} with the state to change (``in`` or ``up``)
* {value} with ``True`` or ``False``
* {id} with the ID of the OSD listed in the osd field

### Reweight OSD
In the Python interpreter, enter:
```
>> import requests
>> result = requests.patch('https://<ceph-mgr>:8003/osd/<id>', json={"reweight": <value>}, auth=("<user>", "<password>"))
>> print result.json()
```
Replace :
* {value} with the new weight
* {id} with the ID of the OSD listed in the osd field

### Change Info on Pool
In the Python interpreter, enter:
```
>> import requests
>> result = requests.patch('https://<ceph-mgr>:8003/pool/<id>', json={"<option>": <value>}, auth=("<user>", "<password>"))
>> print result.json()
```
Replace :
* {id} with the ID the pool listed in the pool field
* {option} with the option to modify
* {value} with the new value of the option

## POST CALLS
### Make a Scheduled Process in OSD
In the Python interpreter, enter:
```
>> import requests
>> result = requests.post('https://<ceph-mgr>:8003/osd/<id>/command', json={"command": "<command>"}, auth=("<user>", "<password>"))
>> print result.json()
```
Replace :
* {id} with the ID of the OSD listed in the osd field
* {command} with the process (``scrub``, ``deep-scrub``, or ``repair``) you want to start. Verify it the process is supported on the OSD, using method GET on -> ``https://<ceph-mgr>:8003/osd/<id>/command``

### Create New Pool
In the Python interpreter, enter:
```
>> import requests
>> result = requests.post('https://<ceph-mgr>:8003/pool', json={"name": "<name>", "pg_num": <number>}, auth=("<user>", "<password>"))
>> print result.json()
```
Replace :
* {name} with the name of the new pool
* {number} with the number of the placement groups

## DELETE CALLS
### Remove Pool
This request is by default forbidden. To allow it, add the following parameter to the Ceph configuration guide :
``
mon_allow_pool_delete = true
``

In the Python interpreter, enter:
```
>> import requests
>> result = requests.delete('https://<ceph-mgr>:8003/pool/<id>', auth=("<user>", "<password>"))
>> print result.json()
```
Replace :
* {id} with the ID the pool listed in the pool field