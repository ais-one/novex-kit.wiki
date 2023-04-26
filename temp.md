- https://docs.docker.com/develop/develop-images/dockerfile_best-practices/#user
- https://kubernetes.io/docs/tasks/configure-pod-container/security-context

```
apiVersion: apps/v1
kind: Deployment
metadata:
  namespace: dssg
  name: 'deploy-fastapix'
  annotations: {}
spec:
  selector:
    matchLabels:
      app: fastapix
  replicas: 1
  template:
    metadata:
      labels:
        app: fastapix
    spec:
      containers:
        - name: container
          image: >-
            <cr>/<proj or ns>/fastapix:1.0.0
          ports:
            - containerPort: 8009
              protocol: TCP
          env: []
          securityContext:
            allowPrivilegeEscalation: true
      imagePullSecrets: []
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 25%
      maxUnavailable: 25%
  paused: false


## Service

apiVersion: v1
kind: Service
metadata:
  name: service-fastapix
  namespace: dssg
spec:
  selector:
    app: fastapix
  ports:
    - protocol: TCP
      port: 8080
      targetPort: 8080

## Routes
kind: Route
apiVersion: route.openshift.io/v1
metadata:
  name: route-fastapix
  namespace: dssg
  labels: {}
spec:
  to:
    kind: Service
    name: service-fastapix
  tls:
    termination: edge
    insecureEdgeTerminationPolicy: ''
    destinationCACertificate: ''
  port:
    targetPort: 8080
```