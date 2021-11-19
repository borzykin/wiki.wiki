[kubectl](https://kubernetes.io/docs/tasks/tools/install-kubectl-windows/)  
[minikube](https://minikube.sigs.k8s.io/docs/start/)  
[YAMLs practice](https://github.com/borzykin/wiki/wiki/Kubernetes-(Single-image-pods-networking))
  
Nodes  
`kubectl get nodes` - basic  
`kubectl get nodes -o wide` - detailed  
Pods  
`kubectl run nginx --image=nginx` - deploy pod named nginx with image of nginx  
`kubectl get pods` - basic info about pods  
`kubectl get pods -o wide` - more info about pods  
`kubectl describe pod nginx` - get even more info about pod  
`kubectl delete pod nginx` - remove pod  
Yaml (Pod)
```
apiVersion: v1
kind: Pod
metadata:
  name: eloapp
  labels:
    env: dev
spec:
  containers:
    - name: user
      image: oborzykin/eloapp:userv1
    - name: game
      image: oborzykin/eloapp:gamev1
```
`kubectl apply -f eloapp.yaml` to create pod using yml  
ReplicaSet  
```
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: eloapp-replicaset
  labels:
    env: dev
spec:
  template:
    metadata:
      name: eloapp
      labels:
        env: dev
    spec:
      containers:
        - name: user
          image: oborzykin/eloapp:userv1
        - name: game
          image: oborzykin/eloapp:gamev1
  replicas: 2
  selector:
    matchLabels:
      env: dev
```
`kubectl create -f rs-definition.yaml` - to create  
`kubectl get replicaset` - get existing replicas  
Deployment
```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: eloapp-deployment
  labels:
    app: eloapp
spec:
  replicas: 2
  selector:
    matchLabels:
      app: eloapp
  template:
    metadata:
      labels:
        app: eloapp
    spec:
      containers:
        - name: user
          image: oborzykin/eloapp:userv1
          ports:
            - containerPort: 8090
        - name: game
          image: oborzykin/eloapp:gamev2
          ports:
            - containerPort: 8080
---
apiVersion: v1
kind: Service
metadata:
  name: eloapp
spec:
  type: NodePort
  selector:
    app: eloapp
  ports:
    - name: game
      port: 8080
      targetPort: 8080
    - name: user
      port: 8090
      targetPort: 8090

```
`kubectl create -f deployemnt-definition.yaml` - to create  
`kubectl get deployments` - get existing deployments  
`kubectl get all` - get info all running stuff  
  
Same stuff can be done as deployment which will enabled rolling updates/rollbacks:  
```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: eloapp-game-deploy
  labels:
    name: game-deploy
spec:
  replicas: 2
  selector:
    matchLabels: 
      app: game
  template:
    metadata:
      name: eloapp-game
      labels:
        app: game
    spec:
      containers:
        - name: game
          image: oborzykin/eloapp:gamev1
          ports:
            - containerPort: 8080
```