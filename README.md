# Kubernetes Pod avec Apache & Nginx Proxy

Ce projet déploie un **Pod Kubernetes** contenant :

- Un conteneur Apache (`httpd`) qui sert une page web sur le port 8080
- Un conteneur Nginx qui agit comme proxy inverse et redirige le trafic entrant (port 80) vers Apache
- Un volume partagé (`emptyDir`) permettant aux deux conteneurs d’accéder aux mêmes fichiers

---

## Prérequis

- Un cluster Kubernetes fonctionnel (ex. `minikube`, `kind`, `k3s`, ou un cluster cloud)
- `kubectl` configuré pour accéder au cluster

---

## Installation

1. Déployer le ConfigMap de Nginx :

```bash
kubectl apply -f manifests/nginx-config.yaml
```

2. Déployer le Pod :

```bash
kubectl apply -f manifests/pod.yaml
```

## Vérification

1. Lister les pods:

```bash
kubectl get pods -o wide
```

2. Vérifier les logs :

```bash
kubectl logs simple-web-page -c apache
kubectl logs simple-web-page -c nginx
```

3. Vérifier que la page est servie:

```bash
kubectl port-forward pod/simple-web-page 8080:80
```

Puis ouvrir dans un navigateur : http://localhost:8080

## Nettoyage

```bash
kubectl delete pod simple-web-page
kubectl delete configmap nginx-config
```
