# Despliegue GitOps con Argo CD y Kubernetes

Despliegue automatizado de una aplicación web (nginx) en Kubernetes (minikube) con Argo CD.
Este repositorio es la fuente de verdad: Argo CD detecta los cambios en `k8s/` y los sincroniza solo con el clúster.

## Estructura

| Archivo | Qué hace |
|---|---|
| `k8s/deployment.yml` | Deployment `webapp`: 2 réplicas iniciales, labels/selectors `app: webapp`, requests/limits de CPU y memoria, puerto 80 |
| `k8s/service.yml` | Service `webapp-svc` tipo NodePort (`80 → 80`, nodePort `30080`) asociado por la etiqueta `app: webapp` |
| `k8s/hpa.yml` | HPA `webapp-hpa`: mínimo 2, máximo 5 réplicas, objetivo 50% de CPU sobre el Deployment `webapp` |
| `argocd-app.yaml` | Aplicación de Argo CD que apunta a la ruta `k8s/` de este repo con Automated Sync (prune + selfHeal) |

## Requisitos

```bash
minikube start
kubectl config use-context minikube
minikube addons enable metrics-server
```

Argo CD instalado en el namespace `argocd`:

```bash
kubectl create namespace argocd
kubectl apply -n argocd --server-side -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl port-forward svc/argocd-server -n argocd 8089:443
```

## Despliegue con Argo CD

```bash
kubectl apply -f argocd-app.yaml -n argocd
kubectl get application deber-argocd -n argocd
kubectl get all,hpa -n gitops-demo
```

## Acceso a la aplicación

```bash
minikube service webapp-svc -n gitops-demo --url
```

## Prueba del HPA (generar carga)

```bash
kubectl run carga -n gitops-demo --rm -it --image=busybox:1.36 --restart=Never -- \
  /bin/sh -c "while true; do wget -q -O- http://webapp-svc > /dev/null; done"
```

En otra terminal:

```bash
kubectl get hpa webapp-hpa -n gitops-demo -w
```

Al subir la CPU por encima del 50% el HPA aumenta las réplicas (hasta 5); al detener la carga vuelve a 2 tras unos minutos.
