# Kubernetes ingress example

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: kiali-ingress
spec:
  rules:
  - host: kiali-10-10-10-11.nip.io
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: kiali
            port:
              number: 20001

---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: host-switch
spec:
  rules:
    - host: red.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: red
                port:
                  number: 80
    - host: green.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: green
                port:
                  number: 80

---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: url-switch
spec:
  rules:
    - http:
        paths:
          - path: /blue
            pathType: Prefix
            backend:
              service:
                name: blue
                port:
                  number: 80
          - path: /red
            pathType: Prefix
            backend:
              service:
                name: red
                port:
                  number: 80

---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: test-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  rules:
    - http:
        paths:
          - path: /pay
            pathType: Prefix
            backend:
              service:
                name: pay-service
                port:
                  number: 8282

---
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: kibana
  annotations:
    nginx.org/ssl-services: "kibana-kb-http"
spec:
  tls:
  - hosts:
    - kibana.NODE.nip.io
    secretName: tls-k8s-kibana-ingress
  rules:
  - host: "kibana.nip.io"
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: kibana-kb-http
            port:
              number: 5601

```
