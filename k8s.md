```
apiVersion: v1
items:
- apiVersion: v1
  kind: Service
  metadata:
    name: telegram-bili-feed-helper
  spec:
    selector:
      dev.okteto.com/container: telegram-bili-feed-helper
- apiVersion: apps/v1
  kind: Deployment
  metadata:
    name: telegram-bili-feed-helper
  spec:
    selector:
      matchLabels:
        dev.okteto.com/container: telegram-bili-feed-helper
    template:
      metadata:
        labels:
          dev.okteto.com/container: telegram-bili-feed-helper
      spec:
        containers:
        - env:
          - name: TOKEN
            value: 1143026161:AAEbVpZIKErt0mHTklW1RX2h5w9EzLBhVHw
          image: simonsmh/telegram-bili-feed-helper:latest
          imagePullPolicy: Always
          name: telegram-bili-feed-helper
          resources: 
            requests:
              cpu: "2"
              memory: "4Gi"
            limits:
              cpu: "2"
              memory: "4Gi"
kind: List
metadata:
  resourceVersion: ""
  selfLink: ""
```