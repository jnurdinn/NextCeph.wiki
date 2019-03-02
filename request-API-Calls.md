You can use the `/request` endpoint to poll the state of a request you scheduled with any **DELETE**, **POST** or **PATCH** method. These methods are by default asynchronous since it may take longer for them to finish execution. You can modify this behaviour by appending ``?wait=1`` to the request url. The returned request will then always be completed.

The **POST** method of the ``/request`` method provides a passthrough for the ceph mon commands as defined in [``src/mon/MonCommands.h``](https://github.com/ceph/ceph/blob/master/src/mon/MonCommands.h)

Let’s consider the following command:
```
COMMAND("osd ls " \
        "name=epoch,type=CephInt,range=0,req=false", \
        "show all OSD ids", "osd", "r", "cli,rest")
```

The **prefix** is ``osd ls``. The optional argument’s name is ``epoch`` and it is of type ``CephInt``, i.e. ``integer``. This means that you need to do the following **POST** request to schedule the command in PHP:
```
$jsondata = array('prefix'=>'osd ls','epoch'=> 0 );
$jsondata = json_encode($jsondata);
$url = 'https://'.$nc_config['mgr_host'].':'.$nc_config['mgr_port'].'/request?wait=1';
$login = $nc_config['user'];
$pass = $nc_config['psswd'];
$ch = curl_init();
curl_setopt($ch, CURLOPT_URL,$url);
curl_setopt($ch, CURLOPT_SSL_VERIFYHOST, 0);
curl_setopt($ch, CURLOPT_SSL_VERIFYPEER, 0);
curl_setopt($ch, CURLOPT_HTTPAUTH, CURLAUTH_BASIC);
curl_setopt($ch, CURLOPT_USERPWD, "$login:$pass");
curl_setopt($ch, CURLOPT_RETURNTRANSFER, 1);
curl_setopt($ch, CURLOPT_POST, true);
curl_setopt($ch, CURLOPT_POSTFIELDS, $jsondata);
```