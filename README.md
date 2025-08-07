## Running a cluster with a standalone pod (NGINX)


To start a Kubernetes Cluster using minikube on local machine. I created the cluster with the docker driver.
```
$ minikube start
```

To run a pod from a file
```
$ kubectl create -f pod.yaml
```

To get more information on a specific pod.
```
$ kubectl get pod nginx-pod -o wide
```

All events from the pod
```
$ kubectl describe pod nginx-pod
```

To expose a running pod
```
$ kubectl port-forward nginx-pod 8080:80
```

To stop a pod
```
$ kubectl delete pod nginx-pod
```

To stop the cluster
```
$ minikube delete
```

Kubernetes Architecture
<picture>
	<img src="https://raw.githubusercontent.com/cyberpsychofc/Kubernetes/main/components-of-kubernetes.svg"/>
</picture>
