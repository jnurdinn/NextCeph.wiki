You can use the `/request` endpoint to poll the state of a request you scheduled with any **DELETE**, **POST** or **PATCH** method. These methods are by default asynchronous since it may take longer for them to finish execution. You can modify this behaviour by appending ``?wait=1`` to the request url. The returned request will then always be completed.

The **POST** method of the ``/request`` method provides a passthrough for the ceph mon commands as defined in [``src/mon/MonCommands.h``](https://github.com/ceph/ceph/blob/master/src/mon/MonCommands.h)

Let’s consider the following command:
```
COMMAND("osd ls " \
        "name=epoch,type=CephInt,range=0,req=false", \
        "show all OSD ids", "osd", "r", "cli,rest")
```

The **prefix** is ``osd ls``. The optional argument’s name is ``epoch`` and it is of type ``CephInt``, i.e. ``integer``. This means that you need to do the following **POST** request to schedule the command. On PHP, you can use these codes below:
```
<?php
//Define prefix
$jsondata = array('prefix'=>'osd ls','epoch'=> 0 );
$jsondata = json_encode($jsondata);

//Call curl request using method POST
$url = 'https://'.$ip.':'.$port.'/request?wait=1';
$ch = curl_init();
curl_setopt($ch, CURLOPT_URL,$url);
curl_setopt($ch, CURLOPT_SSL_VERIFYHOST, 0);
curl_setopt($ch, CURLOPT_SSL_VERIFYPEER, 0);
curl_setopt($ch, CURLOPT_HTTPAUTH, CURLAUTH_BASIC);
curl_setopt($ch, CURLOPT_USERPWD, "$login:$pass");
curl_setopt($ch, CURLOPT_RETURNTRANSFER, 1);
curl_setopt($ch, CURLOPT_POST, true);
curl_setopt($ch, CURLOPT_POSTFIELDS, $jsondata);

//Execute Curl Request and Print It on the Screen
$result = curl_exec($ch);
curl_close($ch);
echo $result;
?>
```
What request command that I used so far:
```
USEFUL REQUEST COMMANDS

[cluster uuid]
'prefix'=>'fsid'

[last 100 logs]
'prefix'=>'log last','num'=>100

[all mon, mgr, osd, mds]
'prefix'=>'node ls'
Output :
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