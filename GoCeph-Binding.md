This is a package used to bind Go with Rados, to set wrappers around Ceph APIs.

Note :
Before starting the preparation, make sure to update to the latest Rados version in order to avoid depency problems. You can check the [instructions here](http://docs.ceph.com/docs/master/start/quick-start-preflight/#ceph-deploy-setup).

## Install Native Rados Library
Install Native Rados Library used for the development
```
# apt install libcephfs-dev librbd-dev librados-dev
```

## Add Go Bindings for Rados Library
Add the library needed for Go
```
# go get github.com/ceph/go-ceph
```