Hereby I enlist all APIs retrieved from ``https://localhost:8003/`` in JSON format :
```
{
    "/": {
        "GET": [
            "Show the basic information for the REST API",
            "This includes values like api version or auth method"
        ]
    },
    "/config/cluster": {
        "GET": [
            "Show all cluster configuration options"
        ]
    },
    "/config/cluster/<arg>": {
        "GET": [
            "Show specific configuration option"
        ]
    },
    "/config/osd": {
        "GET": [
            "Show OSD configuration options"
        ],
        "PATCH": [
            "Modify OSD configration options"
        ]
    },
    "/crush/rule": {
        "GET": [
            "Show crush rules"
        ]
    },
    "/doc": {
        "GET": [
            "Show documentation information"
        ]
    },
    "/mon": {
        "GET": [
            "Show the information for all the monitors"
        ]
    },
    "/mon/<arg>": {
        "GET": [
            "Show the information for the monitor name"
        ]
    },
    "/osd": {
        "GET": [
            "Show the information for all the OSDs"
        ]
    },
    "/osd/<arg>": {
        "GET": [
            "Show the information for the OSD id"
        ],
        "PATCH": [
            "Modify the state (up, in) of the OSD id or reweight it"
        ]
    },
    "/osd/<arg>/command": {
        "GET": [
            "Show implemented commands for the OSD id"
        ],
        "POST": [
            "Run the implemented command for the OSD id"
        ]
    },
    "/pool": {
        "GET": [
            "Show the information for all the pools"
        ],
        "POST": [
            "Create a new pool",
            "Requires name and pg_num dict arguments"
        ]
    },
    "/pool/<arg>": {
        "DELETE": [
            "Remove the pool data for the pool id"
        ],
        "GET": [
            "Show the information for the pool id"
        ],
        "PATCH": [
            "Modify the information for the pool id"
        ]
    },
    "/request": {
        "DELETE": [
            "Remove all the finished requests"
        ],
        "GET": [
            "List all the available requests"
        ],
        "POST": [
            "Pass through method to create any request"
        ]
    },
    "/request/<arg>": {
        "DELETE": [
            "Remove the request id from the database"
        ],
        "GET": [
            "Show the information for the request id"
        ]
    },
    "/server": {
        "GET": [
            "Show the information for all the servers"
        ]
    },
    "/server/<arg>": {
        "GET": [
            "Show the information for the server fqdn"
        ]
    }
}
```

Here's the table for better view:
| /.GET.0                                     | /.GET.1                                              | /config/cluster.GET.0                  | /config/cluster/<arg>.GET.0        | /config/osd.GET.0              | /config/osd.PATCH.0             | /crush/rule.GET.0 | /doc.GET.0                     | /mon.GET.0                                | /mon/<arg>.GET.0                          | /osd.GET.0                            | /osd/<arg>.GET.0                    | /osd/<arg>.PATCH.0                                     | /osd/<arg>/command.GET.0                 | /osd/<arg>/command.POST.0                  | /pool.GET.0                            | /pool.POST.0      | /pool.POST.1                            | /pool/<arg>.DELETE.0                 | /pool/<arg>.GET.0                    | /pool/<arg>.PATCH.0                    | /request.DELETE.0                | /request.GET.0                  | /request.POST.0                           | /request/<arg>.DELETE.0                 | /request/<arg>.GET.0                    | /server.GET.0                            | /server/<arg>.GET.0                      |
| ------------------------------------------- | ---------------------------------------------------- | -------------------------------------- | ---------------------------------- | ------------------------------ | ------------------------------- | ----------------- | ------------------------------ | ----------------------------------------- | ----------------------------------------- | ------------------------------------- | ----------------------------------- | ------------------------------------------------------ | ---------------------------------------- | ------------------------------------------ | -------------------------------------- | ----------------- | --------------------------------------- | ------------------------------------ | ------------------------------------ | -------------------------------------- | -------------------------------- | ------------------------------- | ----------------------------------------- | --------------------------------------- | --------------------------------------- | ---------------------------------------- | ---------------------------------------- |
| Show the basic information for the REST API | This includes values like api version or auth method | Show all cluster configuration options | Show specific configuration option | Show OSD configuration options | Modify OSD configration options | Show crush rules  | Show documentation information | Show the information for all the monitors | Show the information for the monitor name | Show the information for all the OSDs | Show the information for the OSD id | Modify the state (up, in) of the OSD id or reweight it | Show implemented commands for the OSD id | Run the implemented command for the OSD id | Show the information for all the pools | Create a new pool | Requires name and pg_num dict arguments | Remove the pool data for the pool id | Show the information for the pool id | Modify the information for the pool id | Remove all the finished requests | List all the available requests | Pass through method to create any request | Remove the request id from the database | Show the information for the request id | Show the information for all the servers | Show the information for the server fqdn |