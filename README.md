# ЛР 3 — Kubernetes (Docker Desktop)

## Подготовка
- Kubernetes включён в Docker Desktop
- Проверка:
  kubectl get nodes
  -> docker-desktop Ready

## Что сделано
- Собран Docker-образ приложения: lr3-app:1.0
- Создан ConfigMap для переменных окружения
- Создан Deployment с:
  - initContainer (создаёт /data/message.txt)
  - volume emptyDir для /data
  - readinessProbe и livenessProbe
- Создан Service (ClusterIP)
- Проверка через port-forward

## Файлы
- app.py
- Dockerfile
- configmap.yaml
- deployment.yaml
- service.yaml

## Сборка образа
docker build -t lr3-app:1.0 .

## Применение манифестов
kubectl apply -f configmap.yaml
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml

## Проверка статуса
kubectl get pods
kubectl get svc

## Проверка доступа
1) Проброс порта:
kubectl port-forward svc/lr3-app-svc 8003:8000

2) В другой вкладке:
curl http://localhost:8003

Ожидаемый ответ:
Hello_from_initcontainer

## Очистка
kubectl delete -f service.yaml
kubectl delete -f deployment.yaml
kubectl delete -f configmap.yaml
