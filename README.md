# 2.0 Домашнее задание к занятию «Как работает сеть в K8s» - Старцев Данила Антонович

### Цель задания

Настроить сетевую политику доступа к подам.

### Чеклист готовности к домашнему заданию

1. Кластер K8s с установленным сетевым плагином Calico.

### Инструменты и дополнительные материалы, которые пригодятся для выполнения задания

1. [Документация Calico](https://www.tigera.io/project-calico/).
2. [Network Policy](https://kubernetes.io/docs/concepts/services-networking/network-policies/).
3. [About Network Policy](https://docs.projectcalico.org/about/about-network-policy).

-----

### Задание 1. Создать сетевую политику или несколько политик для обеспечения доступа

1. Создать deployment'ы приложений frontend, backend и cache и соответсвующие сервисы.
2. В качестве образа использовать network-multitool.
3. Разместить поды в namespace App.
4. Создать политики, чтобы обеспечить доступ frontend -> backend -> cache. Другие виды подключений должны быть запрещены.
5. Продемонстрировать, что трафик разрешён и запрещён.

Манифесты:
- [frontend.yaml](./manifests/frontend.yaml)
- [backend.yaml](./manifests/backend.yaml)
- [cache.yaml](./manifests/cache.yaml)
- [default-deny.yaml](./manifests/default-deny.yaml)
- [allow-frontend-backend.yaml](./manifests/allow-frontend-backend.yaml)
- [allow-backend-cache.yaml](./manifests/allow-backend-cache.yaml)

Политики:
1. `default-deny-ingress` — запрещает весь входящий трафик в namespace `app`.
2. `allow-frontend-to-backend` — разрешает входящий трафик к `backend` только от `frontend` на порт 80.
3. `allow-backend-to-cache` — разрешает входящий трафик к `cache` только от `backend` на порт 80.

Поды и политики:
```bash
kubectl get pods -n app
kubectl get networkpolicy -n app
```
![Задание 1](img/4.png)


Проверка разрешённого трафика (frontend -> backend -> cache):

```bash
kubectl exec -n app deploy/frontend -- curl -s --max-time 5 http://backend.app.svc.cluster.local
kubectl exec -n app deploy/backend -- curl -s --max-time 5 http://cache.app.svc.cluster.local
```
Проверка запрещённого трафика (таймаут, exit code 28):
```bash
kubectl exec -n app deploy/frontend -- curl -s --max-time 5 http://cache.app.svc.cluster.local
kubectl exec -n app deploy/backend -- curl -s --max-time 5 http://frontend.app.svc.cluster.local
kubectl exec -n app deploy/cache -- curl -s --max-time 5 http://backend.app.svc.cluster.local
```

![Задание 1](img/3.png)
![Задание 1](img/4.png)

### Правила приёма работы

1. Домашняя работа оформляется в своём Git-репозитории в файле README.md. Выполненное домашнее задание пришлите ссылкой на .md-файл в вашем репозитории.
2. Файл README.md должен содержать скриншоты вывода необходимых команд, а также скриншоты результатов.
3. Репозиторий должен содержать тексты манифестов или ссылки на них в файле README.md.