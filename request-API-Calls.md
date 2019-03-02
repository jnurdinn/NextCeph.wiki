You can use the `/request` endpoint to poll the state of a request you scheduled with any **DELETE**, **POST** or **PATCH** method. These methods are by default asynchronous since it may take longer for them to finish execution. You can modify this behaviour by appending ``?wait=1`` to the request url. The returned request will then always be completed.

The **POST** method of the ``/request`` method provides a passthrough for the ceph mon commands as defined in [``src/mon/MonCommands.h``](https://github.com/ceph/ceph/blob/master/src/mon/MonCommands.h)

Let’s consider the following command: