# 1.9 Домашнее задание к занятию «Установка Kubernetes» - Старцев Данила Антонович

### Цель задания

Установить кластер K8s.

### Чеклист готовности к домашнему заданию

1. Развёрнутые ВМ с ОС Ubuntu 20.04-lts.


### Инструменты и дополнительные материалы, которые пригодятся для выполнения задания

1. [Инструкция по установке kubeadm](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/create-cluster-kubeadm/).
2. [Документация kubespray](https://kubespray.io/).

-----

### Задание 1. Установить кластер k8s с 1 master node

1. Подготовка работы кластера из 5 нод: 1 мастер и 4 рабочие ноды.
2. В качестве CRI — containerd.
3. Запуск etcd производить на мастере.
4. Способ установки выбрать самостоятельно.

### Архитектура кластера
- 5 нод: 1 control-plane (`k8s-lab-control-plane`) + 4 worker (`k8s-lab-worker`, `k8s-lab-worker2`, `k8s-lab-worker3`, `k8s-lab-worker4`)
- CRI: containerd
- etcd: запущен на control-plane (static pod `etcd-k8s-lab-control-plane`)
- Способ установки: **Kind (Kubernetes IN Docker)** — внутри узлов используются containerd и kubeadm; конфигурация кластера задана в [kind-config.yaml](./manifests/kind-config.yaml)

> Из-за ограничений локальной ВМ (ресурсы диска/вложенная виртуализация) вместо полноценных 5 VM через Multipass использован Kind: каждая «нода» — контейнер с systemd, containerd, kubelet и kubeadm, что сохраняет все свойства кластера Kubernetes (1 master + 4 worker, CRI containerd, etcd на мастере).

### Манифест / конфигурация кластера
- [kind-config.yaml](./manifests/kind-config.yaml)

```bash
kubectl get nodes -o wide
```
![Задание 1](img/1.png)
![Задание 1](img/2.png)
![Задание 1](img/3.png)

## Дополнительные задания (со звёздочкой)

**Настоятельно рекомендуем выполнять все задания под звёздочкой.** Их выполнение поможет глубже разобраться в материале.   
Задания под звёздочкой необязательные к выполнению и не повлияют на получение зачёта по этому домашнему заданию. 

------
### Задание 2*. Установить HA кластер

1. Установить кластер в режиме HA.
2. Использовать нечётное количество Master-node.
3. Для cluster ip использовать keepalived или другой способ.

### Конфигурация
- **3 control-plane ноды** (нечётное количество для кворума etcd)
- **2 worker-ноды**
- Способ обеспечения HA / единого cluster IP: встроенный внешний балансировщик Kind (`k8s-ha-external-load-balancer`), который выступает единой точкой входа к API-серверам (аналог VIP / keepalived в Bare-metal/VirtualBox-инсталляции).
- Манифест конфигурации: [kind-ha.yaml](./manifests/kind-ha.yaml)

```bash
kind create cluster --name k8s-ha --config manifests/kind-ha.yaml
kubectl get nodes
```
![Задание 2](img/4.png)

Проверка control-plane нод:
```bash
kubectl get nodes -l node-role.kubernetes.io/control-plane
```

Поды etcd на каждом мастере:
```bash
kubectl get pods -n kube-system -l component=etcd -o wide
```
Единый endpoint и балансировщик:
```bash
docker ps --filter name=k8s-ha
kubectl cluster-info
kubectl -n kube-system get cm kubeadm-config -o yaml | grep -i controlPlaneEndpoint
```
![Задание 2](img/5.png)

![Задание 2](img/6.png)

### Правила приёма работы

1. Домашняя работа оформляется в своем Git-репозитории в файле README.md. Выполненное домашнее задание пришлите ссылкой на .md-файл в вашем репозитории.
2. Файл README.md должен содержать скриншоты вывода необходимых команд `kubectl get nodes`, а также скриншоты результатов.
3. Репозиторий должен содержать тексты манифестов или ссылки на них в файле README.md.