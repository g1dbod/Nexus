---
updated: 27.09.2025
created: 27.09.2025
---

# Kubernetes - оркестрация контейнеров

Kubernetes (K8s) — это программная платформа с открытым исходным кодом для автоматического управления контейнеризованными приложениями. Она предоставляет базовые механизмы для развертывания, масштабирования и поддержки контейнеров в распределенной среде.[^5][^7]

## История и назначение

Kubernetes был разработан инженерами Google на основе внутренней системы управления кластерами Borg. Название происходит от греческого слова, означающего «рулевой» или «штурман». Google открыл исходный код проекта в 2014 году, а версия 1.0 была выпущена в 2015 году под управлением Cloud Native Computing Foundation (CNCF).[^3][^7]

### Основные задачи Kubernetes

Kubernetes решает следующие задачи:

- Автоматическое развертывание и управление контейнерами
- Равномерное распределение аппаратных ресурсов
- Автоматизация процессов обновления и отладки
- Горизонтальное и вертикальное масштабирование приложений
- Обеспечение высокой доступности сервисов
- Управление конфигурациями и секретами[^5]


## Архитектура Kubernetes

### Control Plane (Управляющий слой)

Control Plane отвечает за принятие глобальных решений о кластере и реагирует на события кластера. Основные компоненты:

**API Server** — центральная точка управления, обрабатывает все REST API запросы для управления кластером.

**etcd** — распределенное хранилище ключ-значение, содержащее все данные конфигурации кластера.

**Scheduler** — компонент, который назначает поды на узлы на основе требований к ресурсам и политик размещения.

**Controller Manager** — запускает контроллеры, которые регулируют состояние кластера и обеспечивают соответствие желаемому состоянию.

### Worker Nodes (Рабочие узлы)

Рабочие узлы выполняют контейнеризованные приложения. Основные компоненты:

**kubelet** — агент, работающий на каждом узле, который обеспечивает запуск контейнеров в подах.

**kube-proxy** — сетевой прокси, поддерживающий сетевые правила на узлах.

**Container Runtime** — среда выполнения контейнеров (Docker, containerd, CRI-O).[^1][^4]

## Основные объекты и концепции

### Pod

Pod — это наименьшая развертываемая единица в Kubernetes, которая может содержать один или несколько контейнеров. Все контейнеры в поде разделяют сетевые ресурсы и хранилище.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: example-pod
spec:
  containers:
  - name: web-container
    image: nginx:latest
    ports:
    - containerPort: 80
```


### Deployment

Deployment управляет репликами подов и обеспечивает декларативные обновления приложений.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.20
        ports:
        - containerPort: 80
```


### Service

Service определяет логический набор подов и политику доступа к ним, обеспечивая стабильную сетевую точку доступа.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  selector:
    app: nginx
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
  type: LoadBalancer
```


### ConfigMap и Secret

**ConfigMap** хранит конфигурационные данные в парах ключ-значение:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  database_url: "mysql://db:3306/myapp"
  debug: "true"
```

**Secret** хранит чувствительную информацию, такую как пароли и токены:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: mysecret
type: Opaque
data:
  username: YWRtaW4=  # base64 encoded
  password: cGFzc3dvcmQ=
```


## Установка Kubernetes

### Minikube для локальной разработки

```bash
# Установка minikube
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube

# Запуск локального кластера
minikube start

# Проверка статуса
minikube status
```


### Kubectl - клиент командной строки

```bash
# Установка kubectl
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install kubectl /usr/local/bin/

# Проверка подключения к кластеру
kubectl cluster-info
kubectl get nodes
```


## Основные команды kubectl

### Управление подами

```bash
# Создание пода из YAML файла
kubectl apply -f pod.yaml

# Просмотр подов
kubectl get pods
kubectl get pods -o wide

# Подробная информация о поде
kubectl describe pod pod-name

# Подключение к поду
kubectl exec -it pod-name -- /bin/bash

# Просмотр логов
kubectl logs pod-name
kubectl logs -f pod-name  # следить за логами
```


### Управление развертываниями

```bash
# Создание deployment
kubectl create deployment nginx --image=nginx:latest

# Масштабирование
kubectl scale deployment nginx --replicas=5

# Обновление образа
kubectl set image deployment/nginx nginx=nginx:1.21

# Откат к предыдущей версии
kubectl rollout undo deployment/nginx

# История развертываний
kubectl rollout history deployment/nginx
```


### Управление сервисами

```bash
# Создание сервиса
kubectl expose deployment nginx --port=80 --target-port=80

# Просмотр сервисов
kubectl get services
kubectl get svc

# Проброс порта для тестирования
kubectl port-forward service/nginx 8080:80
```


## Сетевая модель Kubernetes

Kubernetes использует модель плоской сети, где каждый Pod получает уникальный IP-адрес в пределах кластера. Основные принципы:

- Все поды могут взаимодействовать друг с другом без NAT
- Все узлы могут взаимодействовать со всеми подами без NAT
- IP-адрес, который видит под у себя, совпадает с тем, который видят другие[^8]


### CNI (Container Network Interface)

Kubernetes использует CNI-плагины для настройки сетевых интерфейсов:

**Популярные CNI-плагины:**

- **Calico** — обеспечивает сетевую политику и маршрутизацию BGP
- **Flannel** — простой оверлейный сетевой плагин
- **Cilium** — использует eBPF для высокопроизводительной сети
- **Weave Net** — создает виртуальную сеть между узлами[^8]


## Управление ресурсами

### Namespace

Namespace обеспечивают виртуальную сегментацию кластера:

```bash
# Создание namespace
kubectl create namespace production

# Просмотр namespace
kubectl get namespaces

# Работа с конкретным namespace
kubectl get pods -n production
kubectl apply -f deployment.yaml -n production
```


### ResourceQuota и LimitRange

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: compute-quota
  namespace: production
spec:
  hard:
    requests.cpu: "1000m"
    requests.memory: 2Gi
    limits.cpu: "2000m"
    limits.memory: 4Gi
    persistentvolumeclaims: "10"
```


## Мониторинг и отладка

### Проверка состояния кластера

```bash
# Общая информация о кластере
kubectl cluster-info
kubectl get componentstatus

# Состояние узлов
kubectl get nodes
kubectl describe node node-name

# Использование ресурсов
kubectl top nodes
kubectl top pods
```


### Отладка проблем

```bash
# События кластера
kubectl get events --sort-by=.metadata.creationTimestamp

# Проблемы с подом
kubectl describe pod problematic-pod
kubectl logs problematic-pod --previous

# Тестирование сетевой связности
kubectl run test-pod --image=busybox --rm -it -- /bin/sh
```


## Хранение данных

### Volumes

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: volume-pod
spec:
  containers:
  - name: app
    image: nginx
    volumeMounts:
    - name: data-volume
      mountPath: /data
  volumes:
  - name: data-volume
    emptyDir: {}
```


### PersistentVolume и PersistentVolumeClaim

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: mysql-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 10Gi
```


## Автоматизация и CI/CD

### Helm - пакетный менеджер

```bash
# Установка Helm
curl https://get.helm.sh/helm-v3.12.0-linux-amd64.tar.gz | tar xz
sudo mv linux-amd64/helm /usr/local/bin/

# Установка приложения из Helm chart
helm repo add stable https://charts.helm.sh/stable
helm install my-release stable/mysql
```


### GitOps с ArgoCD

ArgoCD обеспечивает непрерывную доставку приложений в Kubernetes кластеры из Git-репозиториев, следуя принципам GitOps.

Kubernetes представляет собой мощную платформу для оркестрации контейнеров, которая стала индустриальным стандартом для управления современными облачными приложениями. Его декларативный подход, богатая экосистема и активное сообщество делают его незаменимым инструментом для DevOps и разработки в облачной среде.
<span style="display:none">[^10][^2][^6][^9]</span>

<div align="center">⁂</div>

[^1]: https://kubernetes.io/ru/docs/concepts/

[^2]: https://kubernetes.io/ru/docs/concepts/overview/what-is-kubernetes/

[^3]: https://blog.skillfactory.ru/glossary/kubernetes/

[^4]: https://habr.com/ru/articles/258443/

[^5]: https://selectel.ru/blog/kubernetes-review/

[^6]: https://aws.amazon.com/ru/what-is/kubernetes-cluster/

[^7]: https://blog.colobridge.net/2023/12/kubernetes-what-is-it/

[^8]: https://habr.com/ru/articles/886528/

[^9]: https://redos.red-soft.ru/base/redos-7_3/7_3-administation/7_3-containers/7_3-kubernetes/7_3-kuber/

[^10]: https://timeweb.com/ru/community/articles/osnovnye-ponyatiya-v-kubernetes

