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
            <cr>/<proj>/fastapix:latest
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
