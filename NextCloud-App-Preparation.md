For easier development, we are going to prepare a development environment for Nextcloud and generate a Skeleton App. In this documentation, I am going to use version 14. 

## Retrieve the Development Environment
Clone Nextcloud Server Repo from Github:
```
# git clone https://github.com/nextcloud/server --branch stable14
# cd server
# git submodule update --init
```

## Start the Development Server
Start the Development Server using PHP by typing this commands:
```
# php -S localhost:9000
```
In this case, we're going serve the Nextcloud via localhost on port 9000.

## Prepare Skeleton App
Prepare a Skeleton App, which can be generated [here](https://apps.nextcloud.com/developer/apps/generate).

Download the compressed file and place it in the `/apps` directory. You can then enable your recently made skeleton app on the [App Page](http://localhost:9000/index.php/settings/apps).