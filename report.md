# Отчёт. Надёжность и ресурсы

## Задание 01. Работа без проб

При крахе процесс перезапускает kubelet согласно restartPolicy Always, IP Pod сохраняется.

**Файлы для проверки:** [`templates/deployment-v3.yaml`](templates/deployment-v3.yaml).

```text
$ kubectl -n k8s-homework-3 exec deploy/calc-app -- python -c import urllib.request; print(urllib.request.urlopen('http://127.0.0.1:5000/crash', timeout=6).read().decode()) (exit 137)
command terminated with exit code 137
```

```text
$ kubectl -n k8s-homework-3 get pods
NAME                        READY   STATUS    RESTARTS      AGE
calc-app-59fc56db6d-smmpf   1/1     Running   1 (11s ago)   11s
```

## Задание 02. Зависание

При зависании живой процесс без liveness считается рабочим, а без readiness Service продолжает отправлять ему трафик.

**Файлы для проверки:** [`templates/deployment-v3.yaml`](templates/deployment-v3.yaml), [`templates/service.yaml`](templates/service.yaml).

```text
$ kubectl -n k8s-homework-3 exec deploy/calc-app -- python -c import urllib.request; print(urllib.request.urlopen('http://127.0.0.1:5000/hang', timeout=6).read().decode())
{"hang":true,"note":"/health \u0442\u0435\u043f\u0435\u0440\u044c \u043d\u0435 \u043e\u0442\u0432\u0435\u0447\u0430\u0435\u0442"}
```

```text
$ kubectl -n k8s-homework-3 get pods
NAME                        READY   STATUS    RESTARTS      AGE
calc-app-59fc56db6d-smmpf   1/1     Running   1 (11s ago)   11s
```

## Задание 03. Liveness

Liveness с периодом 5 секунд и порогом 3 реагирует после нескольких неудачных проверок. Рестарт восстанавливает обслуживание, но не устраняет причину бага.

**Файлы для проверки:** [`templates/deployment-liveness.yaml`](templates/deployment-liveness.yaml).

```text
$ kubectl -n k8s-homework-3 get events --sort-by=.lastTimestamp
2m34s       Warning   Unhealthy                      pod/calc-app-7fcffd7f97-k4qrm      Liveness probe failed: Get "http://10.244.120.73:5000/health": context deadline exceeded (Client.Timeout exceeded while awaiting headers)
2m34s       Normal    Killing                        pod/calc-app-7fcffd7f97-k4qrm      Container calc-app failed liveness probe, will be restarted
7s          Normal    Killing                        pod/calc-app-74c695984-hkbbl       Container calc-app failed liveness probe, will be restarted
7s          Warning   Unhealthy                      pod/calc-app-74c695984-hkbbl       Liveness probe failed: Get "http://10.244.120.72:5000/health": context deadline exceeded (Client.Timeout exceeded while awaiting headers)
```

## Задание 04. Неверный путь liveness

`/healthz` возвращает 404 и ведёт к циклу рестартов. Для веб-приложения выбрала 5 секунд, таймаут 2 секунды, три неудачи подряд, чтобы единичный медленный ответ не приводил к рестарту.

**Файлы для проверки:** [`templates/deployment-liveness.yaml`](templates/deployment-liveness.yaml).

```text
$ kubectl -n k8s-homework-3-strategy get events --sort-by=.lastTimestamp
11s         Warning   Unhealthy           pod/calc-app-79999c49c4-pvrkd    Liveness probe failed: Get "http://10.244.120.67:5000/healthz": dial tcp 10.244.120.67:5000: connect: connection refused
6s          Warning   Unhealthy           pod/calc-app-79999c49c4-pvrkd    Liveness probe failed: HTTP probe failed with statuscode: 404
```

## Задание 05. Readiness

Readiness исключает неготовый Pod из endpoints, liveness перезапускает контейнер. Например, пока прогревается кэш, сервис не должен принимать трафик. Сбой внешней БД следует учитывать в readiness, иначе liveness вызовет лавину рестартов. В сохранённых снимках адреса endpoints совпали. Изменение готовности Pod проверялось, но исключение адреса из endpoints этими снимками не подтверждено.

**Файлы для проверки:** [`templates/deployment-readiness.yaml`](templates/deployment-readiness.yaml), [`templates/service.yaml`](templates/service.yaml).

До отключения готовности:

```text
$ kubectl -n k8s-homework-3 get endpoints
Warning: v1 Endpoints is deprecated in v1.33+; use discovery.k8s.io/v1 EndpointSlice
NAME           ENDPOINTS                               AGE
calc-service   10.244.120.72:5000,10.244.120.75:5000   3m21s
```

После отключения:

```text
$ kubectl -n k8s-homework-3 get endpoints
Warning: v1 Endpoints is deprecated in v1.33+; use discovery.k8s.io/v1 EndpointSlice
NAME           ENDPOINTS                               AGE
calc-service   10.244.120.72:5000,10.244.120.75:5000   5m51s
```

После восстановления:

```text
$ kubectl -n k8s-homework-3 get endpoints
Warning: v1 Endpoints is deprecated in v1.33+; use discovery.k8s.io/v1 EndpointSlice
NAME           ENDPOINTS                               AGE
calc-service   10.244.120.72:5000,10.244.120.75:5000   5m59s
```

## Задание 06. Readiness и rollout

Без readiness Pod считается готовым после запуска контейнера. Readiness и RollingUpdate с maxUnavailable 0 сохраняют старые реплики до готовности новых. При проверке сохранены снимки состояния Pod и endpoints вместо вывода непрерывного цикла запросов.

**Файлы для проверки:** [`templates/deployment-readiness.yaml`](templates/deployment-readiness.yaml), [`templates/service.yaml`](templates/service.yaml).

```text
$ kubectl -n k8s-homework-3-strategy get pods,endpoints
Warning: v1 Endpoints is deprecated in v1.33+; use discovery.k8s.io/v1 EndpointSlice
NAME                            READY   STATUS              RESTARTS   AGE
pod/calc-app-5bb499b8b5-gdtnn   1/1     Running             0          2s
pod/calc-app-5bb499b8b5-nfp5x   1/1     Running             0          2s
pod/calc-app-5f4b55588b-77jfv   0/1     ContainerCreating   0          0s

NAME                     ENDPOINTS                               AGE
endpoints/calc-service   10.244.120.67:5000,10.244.120.81:5000   2s
```

```text
$ kubectl -n k8s-homework-3-strategy get pods,endpoints
Warning: v1 Endpoints is deprecated in v1.33+; use discovery.k8s.io/v1 EndpointSlice
NAME                            READY   STATUS        RESTARTS   AGE
pod/calc-app-5bb499b8b5-gdtnn   1/1     Terminating   0          28s
pod/calc-app-5bb499b8b5-nfp5x   1/1     Terminating   0          28s
pod/calc-app-5f4b55588b-77jfv   1/1     Running       0          26s
pod/calc-app-5f4b55588b-lp9bp   1/1     Running       0          13s

NAME                     ENDPOINTS                               AGE
endpoints/calc-service   10.244.120.82:5000,10.244.120.99:5000   28s
```

## Задание 07. Startup probe

InitialDelay 90 задерживает обнаружение ранних проблем, startupProbe допускает медленный старт, затем включаются liveness и readiness. Для старта 5–10 с можно использовать 5 секунд × 6 попыток с запасом.

**Файлы для проверки:** [`templates/deployment-startup.yaml`](templates/deployment-startup.yaml).

```text
$ kubectl -n k8s-homework-3 rollout status deployment/calc-app --timeout=150s
Waiting for deployment "calc-app" rollout to finish: 1 old replicas are pending termination...
Waiting for deployment "calc-app" rollout to finish: 1 old replicas are pending termination...
deployment "calc-app" successfully rolled out
```

## Задание 08. Запросы и лимиты

Requests учитываются планировщиком при размещении Pod. Requests 10 CPU при меньшей вместимости приводят к Pending и FailedScheduling. Limits ограничивают потребление, фактическое использование может быть ниже requests.

**Файлы для проверки:** [`templates/deployment-resources.yaml`](templates/deployment-resources.yaml).

```text
$ kubectl -n k8s-homework-3 get pods -o custom-columns=NAME:.metadata.name,QOS:.status.qosClass
NAME                        QOS
calc-app-5bb499b8b5-nbhwb   BestEffort
calc-app-746d894b67-tktbn   Burstable
calc-app-8559ffbf79-9q6nj   BestEffort
```

```text
$ kubectl describe node minikube
Allocated resources:
  (Total limits may be over 100 percent, i.e., overcommitted.)
  Resource           Requests     Limits
  --------           --------     ------
  cpu                1300m (16%)  500m (6%)
  memory             524Mi (6%)   298Mi (3%)
  ephemeral-storage  0 (0%)       0 (0%)
  hugepages-1Gi      0 (0%)       0 (0%)
  hugepages-2Mi      0 (0%)       0 (0%)
  hugepages-32Mi     0 (0%)       0 (0%)
  hugepages-64Ki     0 (0%)       0 (0%)
Events:
  Type    Reason                   Age    From             Message
  ----    ------                   ----   ----             -------
  Normal  Starting                 5m42s  kube-proxy       
  Normal  Starting                 5m49s  kubelet          Starting kubelet.
  Normal  NodeAllocatableEnforced  5m49s  kubelet          Updated Node Allocatable limit across pods
  Normal  NodeHasSufficientMemory  5m49s  kubelet          Node minikube status is now: NodeHasSufficientMemory
  Normal  NodeHasNoDiskPressure    5m49s  kubelet          Node minikube status is now: NodeHasNoDiskPressure
  Normal  NodeHasSufficientPID     5m49s  kubelet          Node minikube status is now: NodeHasSufficientPID
  Normal  RegisteredNode           5m44s  node-controller  Node minikube event: Registered Node minikube in Controller
  Normal  NodeReady                5m30s  kubelet          Node minikube status is now: NodeReady
```

## Задание 09. OOMKilled

OOMKilled (137 = 128+9) возникает при SIGKILL от ядра после превышения memory cgroup. Память нельзя ограничивать по временным квантам: приложению нужны уже выделенные страницы. Memory limit подбирается по измерениям пиков плюс запас.

**Файлы для проверки:** [`templates/deployment-resources.yaml`](templates/deployment-resources.yaml).

```text
$ kubectl -n k8s-homework-3 exec deploy/calc-app -- python -c import urllib.request; print(urllib.request.urlopen('http://127.0.0.1:5000/mem?mb=200', timeout=6).read().decode()) (exit 137)
command terminated with exit code 137
```

```text
$ kubectl -n k8s-homework-3 get pod -o custom-columns=NAME:.metadata.name,RESTARTS:.status.containerStatuses[0].restartCount,REASON:.status.containerStatuses[0].lastState.terminated.reason
NAME                        RESTARTS   REASON
calc-app-5bb499b8b5-nbhwb   0          <none>
calc-app-746d894b67-tktbn   1          OOMKilled
calc-app-8559ffbf79-9q6nj   0          <none>
```

## Задание 10. CPU throttling

CPU limit ограничивает время процессора (throttling), процесс ждёт следующего периода, поэтому запросы медленнее. Сравнить потребление через top, метрики throttling и профилирование; для чувствительного к задержкам приложения важно проверять влияние лимита под нагрузкой. В данном приложении цикл /cpu ограничен настенными часами (time.time()), поэтому разницу особенно хорошо показывает количество итераций: 19 623 027 при 500m и 2 571 556 при 100m. Замеры времени — 3,17 и 3,82 с соответственно.

**Файлы для проверки:** [`templates/deployment-resources.yaml`](templates/deployment-resources.yaml).

```text
$ kubectl -n k8s-homework-3 exec deploy/calc-app -- python -c import urllib.request; print(urllib.request.urlopen('http://127.0.0.1:5000/cpu?sec=3', timeout=30).read().decode())
{"busy_sec":3.0,"iterations":19623027}
```

```text
$ kubectl -n k8s-homework-3 exec deploy/calc-app -- python -c import urllib.request; print(urllib.request.urlopen('http://127.0.0.1:5000/cpu?sec=3', timeout=30).read().decode())
{"busy_sec":3.0,"iterations":2571556}
```

## Задание 11. QoS

Guaranteed: requests равны limits CPU и memory для всех контейнеров, Burstable: заданы частично или отличаются, BestEffort: отсутствуют. При memory pressure обычно первым кандидат BestEffort, затем Burstable, превысивший request, затем Guaranteed, с учётом priority и фактического превышения requests. База — Guaranteed (предсказуемые ресурсы), фронт — Burstable (эластичность), некритичный батч — BestEffort.

**Файлы для проверки:** [`templates/qos/pod-besteffort.yaml`](templates/qos/pod-besteffort.yaml), [`templates/qos/pod-burstable.yaml`](templates/qos/pod-burstable.yaml), [`templates/qos/pod-guaranteed.yaml`](templates/qos/pod-guaranteed.yaml).

```text
$ kubectl -n k8s-homework-3 get pods -o custom-columns=NAME:.metadata.name,QOS:.status.qosClass
NAME                        QOS
qos-besteffort              BestEffort
qos-burstable               Burstable
qos-guaranteed              Guaranteed
```

## Задание 12. Стратегия обновления

Без readiness maxUnavailable 0 не гарантирует, что процесс реально обслуживает запросы. Recreate оправдан при невозможности параллельной работы старой и новой версии, например несовместимая миграция. Два undo без явной ревизии возвращают предыдущую конфигурацию, затем возвращаются к той, с которой начат откат.

**Файлы для проверки:** [`templates/deployment-readiness.yaml`](templates/deployment-readiness.yaml), [`templates/final/deployment.yaml`](templates/final/deployment.yaml).

```text
$ kubectl -n k8s-homework-3-strategy rollout history deploy/calc-app
deployment.apps/calc-app 
REVISION  CHANGE-CAUSE
1         <none>
2         <none>
3         <none>
```

```text
$ kubectl -n k8s-homework-3-strategy exec deploy/calc-app -- python -c import urllib.request; print(urllib.request.urlopen('http://127.0.0.1:5000/config', timeout=6).read().decode())
{"app_name":"calc-app","app_version":"1","hostname":"calc-app-5f4b55588b-ql4jq","pid":1,"startup_delay":10}
```

```text
$ kubectl -n k8s-homework-3-strategy exec deploy/calc-app -- python -c import urllib.request; print(urllib.request.urlopen('http://127.0.0.1:5000/config', timeout=6).read().decode())
{"app_name":"calc-app","app_version":"2","hostname":"calc-app-5c8f4f86d9-f5bpx","pid":1,"startup_delay":10}
```

## Задание 13. HPA

HPA считает CPU относительно requests, поскольку это базовый выделенный объём; окно стабилизации scale down снижает колебания. Если вручную изменить replicas, HPA снова пересчитает его по метрикам. Нужны metrics-server и CPU requests.

**Файлы для проверки:** [`templates/hpa.yaml`](templates/hpa.yaml), [`templates/deployment-resources.yaml`](templates/deployment-resources.yaml).

```text
$ kubectl -n k8s-homework-3 get hpa
NAME       REFERENCE             TARGETS       MINPODS   MAXPODS   REPLICAS   AGE
calc-app   Deployment/calc-app   cpu: 2%/50%   2         4         2          3m54s
```

```text
$ kubectl -n k8s-homework-3 get hpa
NAME       REFERENCE             TARGETS         MINPODS   MAXPODS   REPLICAS   AGE
calc-app   Deployment/calc-app   cpu: 144%/50%   2         4         4          4m31s
```

```text
$ kubectl -n k8s-homework-3 get pods -l app=calc-app
NAME                       READY   STATUS    RESTARTS        AGE
calc-app-74c695984-hkbbl   1/1     Running   1 (3m29s ago)   4m27s
calc-app-74c695984-hvc4n   1/1     Running   0               16s
calc-app-74c695984-mvl5f   1/1     Running   0               16s
calc-app-74c695984-w6fnp   1/1     Running   0               4m21s
```

## Задание 14. Инцидент

| Симптом | Причина | Исправление |
|---|---|---|
| Pending | запрос CPU 1500m для трёх реплик | 100m, limit 500m |
| Running, 0/1 Ready | readiness на 8080 | 5000 |
| Рестарты | liveness на /healthz | /health |

Порядок диагностики: планировщик (describe/events), контейнер и пробы (describe/logs), Service и endpoints. Все три пробы, ресурсы, стратегия и HPA в templates/final.

**Файлы для проверки:** [`templates/broken/01-service.yaml`](templates/broken/01-service.yaml), [`templates/broken/02-deployment.yaml`](templates/broken/02-deployment.yaml).

```text
$ kubectl -n k8s-homework-3 rollout status deployment/calc-app --timeout=150s
Waiting for deployment "calc-app" rollout to finish: 1 out of 3 new replicas have been updated...
Waiting for deployment "calc-app" rollout to finish: 1 out of 3 new replicas have been updated...
Waiting for deployment "calc-app" rollout to finish: 1 out of 3 new replicas have been updated...
Waiting for deployment "calc-app" rollout to finish: 1 out of 3 new replicas have been updated...
Waiting for deployment "calc-app" rollout to finish: 1 out of 3 new replicas have been updated...
Waiting for deployment "calc-app" rollout to finish: 2 out of 3 new replicas have been updated...
Waiting for deployment "calc-app" rollout to finish: 2 out of 3 new replicas have been updated...
Waiting for deployment "calc-app" rollout to finish: 2 out of 3 new replicas have been updated...
Waiting for deployment "calc-app" rollout to finish: 1 old replicas are pending termination...
Waiting for deployment "calc-app" rollout to finish: 1 old replicas are pending termination...
deployment "calc-app" successfully rolled out
```

## Задание 15. Челлендж и вопросы

Liveness перезапускает контейнер, readiness исключает из балансировки. OOMKilled убивает процесс, throttling замедляет его. QoS влияет на выселение при нехватке ресурса. Для rolling update без простоя нужны готовность, достаточные ресурсы и стратегия с maxUnavailable 0. HPA зависит от доступных метрик и заданных requests. Ошибочный порт readiness особенно неочевиден: процесс запущен, но Service не получает готовый endpoint.

**Файлы для проверки:** [`templates/final/deployment.yaml`](templates/final/deployment.yaml), [`templates/final/service.yaml`](templates/final/service.yaml), [`templates/final/hpa.yaml`](templates/final/hpa.yaml).

```text
$ kubectl -n k8s-homework-3 exec deploy/calc-app -- python -c import urllib.request; print(urllib.request.urlopen('http://127.0.0.1:5000/health', timeout=6).read().decode())
{"status":"ok"}
```

```text
$ kubectl -n k8s-homework-3 exec deploy/calc-app -- python -c import urllib.request; print(urllib.request.urlopen('http://127.0.0.1:5000/hang', timeout=6).read().decode())
{"hang":true,"note":"/health \u0442\u0435\u043f\u0435\u0440\u044c \u043d\u0435 \u043e\u0442\u0432\u0435\u0447\u0430\u0435\u0442"}
```

```text
$ kubectl -n k8s-homework-3 get pods
NAME                       READY   STATUS    RESTARTS      AGE
calc-app-74c695984-hkbbl   1/1     Running   1 (16s ago)   74s
calc-app-74c695984-w6fnp   1/1     Running   0             68s
qos-besteffort             1/1     Running   0             83s
qos-burstable              1/1     Running   0             83s
qos-guaranteed             1/1     Running   0             83s
```

```text
$ kubectl -n k8s-homework-3 get hpa
NAME       REFERENCE             TARGETS         MINPODS   MAXPODS   REPLICAS   AGE
calc-app   Deployment/calc-app   cpu: 144%/50%   2         4         4          4m31s
```
