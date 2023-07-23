### Access into the pods that do not have bin/sh built into the container
```
kubectl -debug <pod> --attach
```
Or using nixery
```
kubectl run <some name> --image= nixery.dev/shell/curl/wget/htop /bin/sh
```
`/shell/curl/wget/htop` are any number of packages that you need installed in the pod (sidecar)

***

### Trace network traffic in the pod
```
kubectl sniff <pod>
```
This will open up wireshark in the locl machine but sniff traffic in the pod
***

### Local development and test
```
kubectl dev
```
This will build and deploy any application definition in local cluster. Also it will monitor for any source file changes and immediately deploy the changes
***

### Deploy local dev images to work with already existing k8s cluster
```
telepresence
```
***

### Batch job api resources
```
kubectl api-resources|grep batch
```
This will list down available resource types filtered for batch type
eg `cronjobs` and `jobs`
