#### Given we have 2 back-end microservices  
1. **User microservice**. Stores info about users. Has API on port 8080:  
POST ​/api​/v1​/users​/add  
GET ​/api​/v1​/users  
GET ​/api​/v1​/users​/{id}  
2. **Game microservice**. Creates matches between users and store results. Has API on port 8090:  
POST /api​/v1​/games​/add  - To add game, service requires user score which are obtained from user service  
GET ​/api​/v1​/games  
GET ​/api​/v1​/games​/{id}  
Game microservice is configured to lookup for User microservice API on `http://user:8090/` host  
#### Given both services are conteinerized in docker and stored in `oborzykin/eloapp` repository  
  
Create pod definition .yml files for both services:  
User:  
```
apiVersion: v1
kind: Pod
metadata:
  name: eloapp-user
  labels:
    app: user
spec:
  containers:
    - name: user
      image: oborzykin/eloapp:userv1
```
Game:
```
apiVersion: v1
kind: Pod
metadata:
  name: eloapp-game
  labels:
    app: game
spec:
  containers:
    - name: game
      image: oborzykin/eloapp:gamev1
```
Notice that pods should have `labels` for networking and load balancing stuff e.g `app: user` / `app: game`  
  
Create service definition .yml files    
**User service** (NodePort) definition purpose to expose 8090 port with `user` hostname (defined in metadata) to make it accessible to us and Game service (user ClusterIP if no need external access, only between services)  
```
apiVersion: v1
kind: Service
metadata:
  name: user
spec:
  type: NodePort
  ports:
    - targetPort: 8090
      port: 8090
  selector:
    app: user
```
Notice that selector targets specific tag that all user service pods should have  
**Game service** definition purpose to expose 8080 port to us  
```
apiVersion: v1
kind: Service
metadata:
  name: game
spec:
  type: NodePort
  ports:
    - targetPort: 8080
      port: 8080
  selector:
    app: game
```
Notice that selector targets specific tag that all game service pods should have 
  
#### Now we can deploy stuff and test it with commands:  
`kubectl apply -f user-pod-definition.yml`  
`kubectl apply -f game-pod-definition.yml`  
`kubectl apply -f user-service-definition.yml`  
`kubectl apply -f game-service-definition.yml`  
`minikube service game`  
Use swagger for testing  
  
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