# Отчёт. Надёжность и ресурсы

## 01–04. Liveness

При крахе процесс перезапускает kubelet согласно restartPolicy Always, IP Pod сохраняется. При зависании живой процесс без liveness считается рабочим, а без readiness Service продолжает отправлять ему трафик. Liveness с периодом 5 секунд и порогом 3 реагирует после нескольких неудачных проверок. Рестарт восстанавливает обслуживание, но не устраняет причину бага. `/healthz` возвращает 404 и ведёт к циклу рестартов. Для веб-приложения выбрала 5 секунд, таймаут 2 секунды, три неудачи подряд, чтобы единичный медленный ответ не приводил к рестарту.

## 05–07. Readiness и startup

Readiness исключает неготовый Pod из endpoints, liveness перезапускает контейнер. Например, пока прогревается кэш, сервис не должен принимать трафик. Сбой внешней БД следует учитывать в readiness, иначе liveness вызовет лавину рестартов. Без readiness Pod считается готовым после запуска контейнера. Readiness и RollingUpdate с maxUnavailable 0 сохраняют старые реплики до готовности новых. InitialDelay 90 задерживает обнаружение ранних проблем, startupProbe допускает медленный старт, затем включаются liveness и readiness. Для старта 5–10 с можно использовать 5 секунд × 6 попыток с запасом.

## 08–10. Ресурсы

Requests учитываются планировщиком при размещении Pod. Requests 10 CPU при меньшей вместимости приводят к Pending и FailedScheduling. Limits ограничивают потребление, фактическое использование может быть ниже requests. OOMKilled (137 = 128+9) возникает при SIGKILL от ядра после превышения memory cgroup. Память нельзя ограничивать по временным квантам: приложению нужны уже выделенные страницы. Memory limit подбирается по измерениям пиков плюс запас. CPU limit ограничивает время процессора (throttling), процесс ждёт следующего периода, поэтому запросы медленнее. Сравнить потребление через top, метрики throttling и профилирование; для чувствительного к задержкам приложения важно проверять влияние лимита под нагрузкой. В данном приложении цикл /cpu ограничен настенными часами (time.time()), поэтому разницу особенно хорошо показывает количество итераций: 19 623 027 при 500m и 2 571 556 при 100m. Замеры времени — 3,17 и 3,82 с соответственно.

## 11. QoS

Guaranteed: requests равны limits CPU и memory для всех контейнеров, Burstable: заданы частично или отличаются, BestEffort: отсутствуют. При memory pressure обычно первым кандидат BestEffort, затем Burstable, превысивший request, затем Guaranteed, с учётом priority и фактического превышения requests. База — Guaranteed (предсказуемые ресурсы), фронт — Burstable (эластичность), некритичный батч — BestEffort.

## 12–13. Обновление и HPA

Без readiness maxUnavailable 0 не гарантирует, что процесс реально обслуживает запросы. Recreate оправдан при невозможности параллельной работы старой и новой версии, например несовместимая миграция. Два undo без явной ревизии возвращают предыдущую конфигурацию, затем возвращаются к той, с которой начат откат. HPA считает CPU относительно requests, поскольку это базовый выделенный объём; окно стабилизации scale down снижает колебания. Если вручную изменить replicas, HPA снова пересчитает его по метрикам. Нужны metrics-server и CPU requests.

## 14. Инцидент

| Симптом | Причина | Исправление |
|---|---|---|
| Pending | запрос CPU 1500m для трёх реплик | 100m, limit 500m |
| Running, 0/1 Ready | readiness на 8080 | 5000 |
| Рестарты | liveness на /healthz | /health |

Порядок диагностики: планировщик (describe/events), контейнер и пробы (describe/logs), Service и endpoints. Все три пробы, ресурсы, стратегия и HPA в templates/final.

## 15. Челлендж и вопросы

Liveness перезапускает контейнер, readiness исключает из балансировки. OOMKilled убивает процесс, throttling замедляет его. QoS влияет на выселение при нехватке ресурса. Для rolling update без простоя нужны готовность, достаточные ресурсы и стратегия с maxUnavailable 0. HPA зависит от доступных метрик и заданных requests. Ошибочный порт readiness особенно неочевиден: процесс запущен, но Service не получает готовый endpoint.

## Практические результаты

Испытательный namespace: `k8s-homework-3`. Ниже — фактические команды и их выводы; ненулевой exit означает ошибку или ожидаемый отказ при эксперименте.

```text
$ kubectl create namespace k8s-homework-3
namespace/k8s-homework-3 created
```

Манифест `templates/deployment-v3.yaml`

```text
$ kubectl -n k8s-homework-3 apply -f -
deployment.apps/calc-app created
```

Манифест `templates/service.yaml`

```text
$ kubectl -n k8s-homework-3 apply -f -
service/calc-service created
```

```text
$ kubectl -n k8s-homework-3 rollout status deployment/calc-app --timeout=150s
Waiting for deployment "calc-app" rollout to finish: 0 of 1 updated replicas are available...
deployment "calc-app" successfully rolled out
```

```text
$ kubectl -n k8s-homework-3 exec deploy/calc-app -- python -c import urllib.request; print(urllib.request.urlopen('http://127.0.0.1:5000/crash', timeout=6).read().decode()) (exit 137)
command terminated with exit code 137
```

```text
$ kubectl -n k8s-homework-3 get pods
NAME                        READY   STATUS    RESTARTS      AGE
calc-app-59fc56db6d-smmpf   1/1     Running   1 (11s ago)   11s
```

```text
$ kubectl -n k8s-homework-3 exec deploy/calc-app -- python -c import urllib.request; print(urllib.request.urlopen('http://127.0.0.1:5000/hang', timeout=6).read().decode())
{"hang":true,"note":"/health \u0442\u0435\u043f\u0435\u0440\u044c \u043d\u0435 \u043e\u0442\u0432\u0435\u0447\u0430\u0435\u0442"}
```

```text
$ kubectl -n k8s-homework-3 get pods
NAME                        READY   STATUS    RESTARTS      AGE
calc-app-59fc56db6d-smmpf   1/1     Running   1 (11s ago)   11s
```

Манифест `templates/deployment-liveness.yaml`

```text
$ kubectl -n k8s-homework-3 apply -f -
deployment.apps/calc-app configured
```

```text
$ kubectl -n k8s-homework-3 rollout status deployment/calc-app --timeout=150s
Waiting for deployment "calc-app" rollout to finish: 1 old replicas are pending termination...
Waiting for deployment "calc-app" rollout to finish: 1 old replicas are pending termination...
deployment "calc-app" successfully rolled out
```

```text
$ kubectl -n k8s-homework-3 exec deploy/calc-app -- python -c import urllib.request; print(urllib.request.urlopen('http://127.0.0.1:5000/hang', timeout=6).read().decode())
{"hang":true,"note":"/health \u0442\u0435\u043f\u0435\u0440\u044c \u043d\u0435 \u043e\u0442\u0432\u0435\u0447\u0430\u0435\u0442"}
```

```text
$ kubectl -n k8s-homework-3 get pods
NAME                        READY   STATUS        RESTARTS      AGE
calc-app-59fc56db6d-smmpf   1/1     Terminating   1 (35s ago)   35s
calc-app-7fcffd7f97-k4qrm   1/1     Running       0             24s
```

```text
$ kubectl -n k8s-homework-3 get events --sort-by=.lastTimestamp
LAST SEEN   TYPE      REASON              OBJECT                           MESSAGE
35s         Normal    SuccessfulCreate    replicaset/calc-app-59fc56db6d   Created pod: calc-app-59fc56db6d-smmpf
35s         Normal    ScalingReplicaSet   deployment/calc-app              Scaled up replica set calc-app-59fc56db6d from 0 to 1
35s         Normal    Scheduled           pod/calc-app-59fc56db6d-smmpf    Successfully assigned k8s-homework-3/calc-app-59fc56db6d-smmpf to minikube
34s         Normal    Pulled              pod/calc-app-59fc56db6d-smmpf    Container image "calc-app:v3" already present on machine
34s         Normal    Created             pod/calc-app-59fc56db6d-smmpf    Created container: calc-app
34s         Normal    Started             pod/calc-app-59fc56db6d-smmpf    Started container calc-app
24s         Normal    SuccessfulCreate    replicaset/calc-app-7fcffd7f97   Created pod: calc-app-7fcffd7f97-k4qrm
24s         Normal    ScalingReplicaSet   deployment/calc-app              Scaled up replica set calc-app-7fcffd7f97 from 0 to 1
24s         Normal    Scheduled           pod/calc-app-7fcffd7f97-k4qrm    Successfully assigned k8s-homework-3/calc-app-7fcffd7f97-k4qrm to minikube
23s         Normal    Pulled              pod/calc-app-7fcffd7f97-k4qrm    Container image "calc-app:v3" already present on machine
23s         Normal    Started             pod/calc-app-7fcffd7f97-k4qrm    Started container calc-app
23s         Normal    Created             pod/calc-app-7fcffd7f97-k4qrm    Created container: calc-app
23s         Normal    SuccessfulDelete    replicaset/calc-app-59fc56db6d   Deleted pod: calc-app-59fc56db6d-smmpf
23s         Normal    Killing             pod/calc-app-59fc56db6d-smmpf    Stopping container calc-app
23s         Normal    ScalingReplicaSet   deployment/calc-app              Scaled down replica set calc-app-59fc56db6d from 1 to 0
7s          Warning   Unhealthy           pod/calc-app-7fcffd7f97-k4qrm    Liveness probe failed: Get "http://10.244.120.73:5000/health": context deadline exceeded (Client.Timeout exceeded while awaiting headers)
7s          Normal    Killing             pod/calc-app-7fcffd7f97-k4qrm    Container calc-app failed liveness probe, will be restarted
```

Манифест `templates/deployment-readiness.yaml`

```text
$ kubectl -n k8s-homework-3 apply -f -
deployment.apps/calc-app configured
```

```text
$ kubectl -n k8s-homework-3 rollout status deployment/calc-app --timeout=150s
Waiting for deployment "calc-app" rollout to finish: 0 out of 2 new replicas have been updated...
Waiting for deployment "calc-app" rollout to finish: 1 out of 2 new replicas have been updated...
Waiting for deployment "calc-app" rollout to finish: 1 out of 2 new replicas have been updated...
Waiting for deployment "calc-app" rollout to finish: 1 out of 2 new replicas have been updated...
Waiting for deployment "calc-app" rollout to finish: 1 out of 2 new replicas have been updated...
Waiting for deployment "calc-app" rollout to finish: 1 out of 2 new replicas have been updated...
Waiting for deployment "calc-app" rollout to finish: 1 old replicas are pending termination...
Waiting for deployment "calc-app" rollout to finish: 1 old replicas are pending termination...
deployment "calc-app" successfully rolled out
```

```text
$ kubectl -n k8s-homework-3 get endpoints
Warning: v1 Endpoints is deprecated in v1.33+; use discovery.k8s.io/v1 EndpointSlice
NAME           ENDPOINTS                               AGE
calc-service   10.244.120.96:5000,10.244.120.99:5000   39s
```

```text
$ kubectl -n k8s-homework-3 exec calc-app-59fc56db6d-smmpf -- python -c import urllib.request; print(urllib.request.urlopen('http://127.0.0.1:5000/ready/off', timeout=6).read().decode())
{"ready":false}
```

```text
$ kubectl -n k8s-homework-3 get endpoints
Warning: v1 Endpoints is deprecated in v1.33+; use discovery.k8s.io/v1 EndpointSlice
NAME           ENDPOINTS                               AGE
calc-service   10.244.120.96:5000,10.244.120.99:5000   47s
```

```text
$ kubectl -n k8s-homework-3 exec calc-app-59fc56db6d-smmpf -- python -c import urllib.request; print(urllib.request.urlopen('http://127.0.0.1:5000/ready/on', timeout=6).read().decode()) (exit 1)
Error from server (NotFound): pods "calc-app-59fc56db6d-smmpf" not found
```

Манифест `templates/deployment-startup.yaml`

```text
$ kubectl -n k8s-homework-3 apply -f -
deployment.apps/calc-app configured
```

```text
$ kubectl -n k8s-homework-3 rollout status deployment/calc-app --timeout=150s
Waiting for deployment "calc-app" rollout to finish: 1 old replicas are pending termination...
Waiting for deployment "calc-app" rollout to finish: 1 old replicas are pending termination...
deployment "calc-app" successfully rolled out
```

```text
$ kubectl -n k8s-homework-3 get pods
NAME                        READY   STATUS        RESTARTS   AGE
calc-app-5bb499b8b5-nbhwb   1/1     Terminating   0          77s
calc-app-8559ffbf79-9q6nj   1/1     Running       0          65s
```

Манифест `templates/deployment-resources.yaml`

```text
$ kubectl -n k8s-homework-3 apply -f -
deployment.apps/calc-app configured
```

```text
$ kubectl -n k8s-homework-3 rollout status deployment/calc-app --timeout=150s
Waiting for deployment "calc-app" rollout to finish: 1 old replicas are pending termination...
Waiting for deployment "calc-app" rollout to finish: 1 old replicas are pending termination...
deployment "calc-app" successfully rolled out
```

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

```text
$ kubectl -n k8s-homework-3 rollout status deployment/calc-app --timeout=150s
deployment "calc-app" successfully rolled out
```

```text
$ kubectl -n k8s-homework-3 exec deploy/calc-app -- python -c import urllib.request; print(urllib.request.urlopen('http://127.0.0.1:5000/cpu?sec=3', timeout=30).read().decode())
{"busy_sec":3.0,"iterations":19623027}
```

Замер CPU 500m: 3.17 с.

```text
$ kubectl -n k8s-homework-3 set resources deploy/calc-app --limits=cpu=100m,memory=128Mi
deployment.apps/calc-app resource requirements updated
```

```text
$ kubectl -n k8s-homework-3 rollout status deployment/calc-app --timeout=150s
Waiting for deployment "calc-app" rollout to finish: 1 old replicas are pending termination...
Waiting for deployment "calc-app" rollout to finish: 1 old replicas are pending termination...
deployment "calc-app" successfully rolled out
```

```text
$ kubectl -n k8s-homework-3 exec deploy/calc-app -- python -c import urllib.request; print(urllib.request.urlopen('http://127.0.0.1:5000/cpu?sec=3', timeout=30).read().decode())
{"busy_sec":3.0,"iterations":2571556}
```

Замер CPU 100m: 3.82 с.

Манифест `templates/deployment-resources.yaml`

```text
$ kubectl -n k8s-homework-3 apply -f -
deployment.apps/calc-app configured
```

```text
$ kubectl -n k8s-homework-3 rollout status deployment/calc-app --timeout=150s
Waiting for deployment "calc-app" rollout to finish: 1 old replicas are pending termination...
Waiting for deployment "calc-app" rollout to finish: 1 old replicas are pending termination...
deployment "calc-app" successfully rolled out
```

Манифест `templates/qos/pod-besteffort.yaml`

```text
$ kubectl -n k8s-homework-3 apply -f -
pod/qos-besteffort created
```

Манифест `templates/qos/pod-burstable.yaml`

```text
$ kubectl -n k8s-homework-3 apply -f -
pod/qos-burstable created
```

Манифест `templates/qos/pod-guaranteed.yaml`

```text
$ kubectl -n k8s-homework-3 apply -f -
pod/qos-guaranteed created
```

```text
$ kubectl -n k8s-homework-3 get pods -o custom-columns=NAME:.metadata.name,QOS:.status.qosClass
NAME                        QOS
calc-app-5bb499b8b5-nbhwb   BestEffort
calc-app-6f7c4cf95f-4g5mh   Burstable
calc-app-746d894b67-jz7l8   Burstable
calc-app-746d894b67-tktbn   Burstable
calc-app-8559ffbf79-9q6nj   BestEffort
qos-besteffort              BestEffort
qos-burstable               Burstable
qos-guaranteed              Guaranteed
```

```text
$ kubectl -n k8s-homework-3 rollout history deploy/calc-app
deployment.apps/calc-app 
REVISION  CHANGE-CAUSE
1         <none>
2         <none>
3         <none>
4         <none>
6         <none>
7         <none>
```

Манифест `templates/hpa.yaml`

```text
$ kubectl -n k8s-homework-3 apply -f -
horizontalpodautoscaler.autoscaling/calc-app created
```

```text
$ kubectl -n k8s-homework-3 get hpa
NAME       REFERENCE             TARGETS              MINPODS   MAXPODS   REPLICAS   AGE
calc-app   Deployment/calc-app   cpu: <unknown>/50%   1         5         0          0s
```

Манифест `templates/broken/01-service.yaml`

```text
$ kubectl -n k8s-homework-3 apply -f -
service/calc-service unchanged
```

Манифест `templates/broken/02-deployment.yaml`

```text
$ kubectl -n k8s-homework-3 apply -f -
deployment.apps/calc-app configured
```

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

Манифест `templates/final/deployment.yaml`

```text
$ kubectl -n k8s-homework-3 apply -f -
deployment.apps/calc-app configured
```

Манифест `templates/final/service.yaml`

```text
$ kubectl -n k8s-homework-3 apply -f -
service/calc-service unchanged
```

Манифест `templates/final/hpa.yaml`

```text
$ kubectl -n k8s-homework-3 apply -f -
horizontalpodautoscaler.autoscaling/calc-app configured
```

```text
$ kubectl -n k8s-homework-3 rollout status deployment/calc-app --timeout=150s
Waiting for deployment "calc-app" rollout to finish: 1 out of 2 new replicas have been updated...
Waiting for deployment "calc-app" rollout to finish: 1 out of 2 new replicas have been updated...
Waiting for deployment "calc-app" rollout to finish: 1 old replicas are pending termination...
Waiting for deployment "calc-app" rollout to finish: 1 old replicas are pending termination...
deployment "calc-app" successfully rolled out
```

```text
$ kubectl -n k8s-homework-3 get pods,hpa
NAME                            READY   STATUS        RESTARTS      AGE
pod/calc-app-6f7c4cf95f-4g5mh   1/1     Terminating   0             29s
pod/calc-app-746d894b67-jz7l8   1/1     Terminating   0             22s
pod/calc-app-746d894b67-tktbn   1/1     Terminating   1 (45s ago)   47s
pod/calc-app-746d894b67-zjtgv   1/1     Terminating   0             16s
pod/calc-app-746d894b67-zr2c6   1/1     Terminating   0             16s
pod/calc-app-74c695984-hkbbl    1/1     Running       0             12s
pod/calc-app-74c695984-w6fnp    1/1     Running       0             6s
pod/calc-app-d7495c677-f455f    1/1     Terminating   0             16s
pod/calc-app-d7495c677-mmwv9    1/1     Terminating   0             14s
pod/calc-app-d7495c677-s727m    1/1     Terminating   0             15s
pod/qos-besteffort              1/1     Running       0             21s
pod/qos-burstable               1/1     Running       0             21s
pod/qos-guaranteed              1/1     Running       0             21s

NAME                                           REFERENCE             TARGETS              MINPODS   MAXPODS   REPLICAS   AGE
horizontalpodautoscaler.autoscaling/calc-app   Deployment/calc-app   cpu: <unknown>/50%   2         4         2          16s
```

```text
$ kubectl -n k8s-homework-3 exec deploy/calc-app -- python -c import urllib.request; print(urllib.request.urlopen('http://127.0.0.1:5000/health', timeout=6).read().decode())
{"status":"ok"}
```

```text
$ kubectl -n k8s-homework-3 exec deploy/calc-app -- python -c import urllib.request; print(urllib.request.urlopen('http://127.0.0.1:5000/hang', timeout=6).read().decode())
{"hang":true,"note":"/health \u0442\u0435\u043f\u0435\u0440\u044c \u043d\u0435 \u043e\u0442\u0432\u0435\u0447\u0430\u0435\u0442"}
```

```text
$ kubectl -n k8s-homework-3 get pods,hpa
NAME                           READY   STATUS        RESTARTS   AGE
pod/calc-app-74c695984-hkbbl   1/1     Running       0          35s
pod/calc-app-74c695984-w6fnp   1/1     Running       0          29s
pod/calc-app-d7495c677-f455f   1/1     Terminating   0          39s
pod/calc-app-d7495c677-s727m   1/1     Terminating   0          38s
pod/qos-besteffort             1/1     Running       0          44s
pod/qos-burstable              1/1     Running       0          44s
pod/qos-guaranteed             1/1     Running       0          44s

NAME                                           REFERENCE             TARGETS              MINPODS   MAXPODS   REPLICAS   AGE
horizontalpodautoscaler.autoscaling/calc-app   Deployment/calc-app   cpu: <unknown>/50%   2         4         2          39s
```

```text
$ kubectl -n k8s-homework-3 get events --sort-by=.lastTimestamp
LAST SEEN   TYPE      REASON                         OBJECT                             MESSAGE
3m2s        Normal    Scheduled                      pod/calc-app-59fc56db6d-smmpf      Successfully assigned k8s-homework-3/calc-app-59fc56db6d-smmpf to minikube
3m2s        Normal    ScalingReplicaSet              deployment/calc-app                Scaled up replica set calc-app-59fc56db6d from 0 to 1
3m2s        Normal    SuccessfulCreate               replicaset/calc-app-59fc56db6d     Created pod: calc-app-59fc56db6d-smmpf
3m1s        Normal    Pulled                         pod/calc-app-59fc56db6d-smmpf      Container image "calc-app:v3" already present on machine
3m1s        Normal    Created                        pod/calc-app-59fc56db6d-smmpf      Created container: calc-app
3m1s        Normal    Started                        pod/calc-app-59fc56db6d-smmpf      Started container calc-app
2m51s       Normal    SuccessfulCreate               replicaset/calc-app-7fcffd7f97     Created pod: calc-app-7fcffd7f97-k4qrm
2m51s       Normal    Scheduled                      pod/calc-app-7fcffd7f97-k4qrm      Successfully assigned k8s-homework-3/calc-app-7fcffd7f97-k4qrm to minikube
2m51s       Normal    ScalingReplicaSet              deployment/calc-app                Scaled up replica set calc-app-7fcffd7f97 from 0 to 1
2m50s       Normal    SuccessfulDelete               replicaset/calc-app-59fc56db6d     Deleted pod: calc-app-59fc56db6d-smmpf
2m50s       Normal    Killing                        pod/calc-app-59fc56db6d-smmpf      Stopping container calc-app
2m50s       Normal    ScalingReplicaSet              deployment/calc-app                Scaled down replica set calc-app-59fc56db6d from 1 to 0
2m34s       Warning   Unhealthy                      pod/calc-app-7fcffd7f97-k4qrm      Liveness probe failed: Get "http://10.244.120.73:5000/health": context deadline exceeded (Client.Timeout exceeded while awaiting headers)
2m34s       Normal    Killing                        pod/calc-app-7fcffd7f97-k4qrm      Container calc-app failed liveness probe, will be restarted
2m27s       Normal    Created                        pod/calc-app-5bb499b8b5-nbhwb      Created container: calc-app
2m27s       Normal    Started                        pod/calc-app-7fcffd7f97-sbld8      Started container calc-app
2m27s       Normal    Scheduled                      pod/calc-app-7fcffd7f97-sbld8      Successfully assigned k8s-homework-3/calc-app-7fcffd7f97-sbld8 to minikube
2m27s       Normal    SuccessfulCreate               replicaset/calc-app-5bb499b8b5     Created pod: calc-app-5bb499b8b5-nbhwb
2m27s       Normal    Pulled                         pod/calc-app-7fcffd7f97-sbld8      Container image "calc-app:v3" already present on machine
2m27s       Normal    Created                        pod/calc-app-7fcffd7f97-sbld8      Created container: calc-app
2m27s       Normal    Started                        pod/calc-app-5bb499b8b5-nbhwb      Started container calc-app
2m27s       Normal    SuccessfulCreate               replicaset/calc-app-7fcffd7f97     Created pod: calc-app-7fcffd7f97-sbld8
2m27s       Normal    Scheduled                      pod/calc-app-5bb499b8b5-nbhwb      Successfully assigned k8s-homework-3/calc-app-5bb499b8b5-nbhwb to minikube
2m27s       Normal    Pulled                         pod/calc-app-5bb499b8b5-nbhwb      Container image "calc-app:v3" already present on machine
2m27s       Normal    ScalingReplicaSet              deployment/calc-app                Scaled up replica set calc-app-7fcffd7f97 from 1 to 2
2m27s       Normal    ScalingReplicaSet              deployment/calc-app                Scaled up replica set calc-app-5bb499b8b5 from 0 to 1
2m25s       Normal    Started                        pod/calc-app-5bb499b8b5-k96h4      Started container calc-app
2m25s       Normal    ScalingReplicaSet              deployment/calc-app                Scaled up replica set calc-app-5bb499b8b5 from 1 to 2
2m25s       Normal    Scheduled                      pod/calc-app-5bb499b8b5-k96h4      Successfully assigned k8s-homework-3/calc-app-5bb499b8b5-k96h4 to minikube
2m25s       Normal    Pulled                         pod/calc-app-5bb499b8b5-k96h4      Container image "calc-app:v3" already present on machine
2m25s       Normal    SuccessfulCreate               replicaset/calc-app-5bb499b8b5     Created pod: calc-app-5bb499b8b5-k96h4
2m25s       Normal    Created                        pod/calc-app-5bb499b8b5-k96h4      Created container: calc-app
2m25s       Normal    SuccessfulDelete               replicaset/calc-app-7fcffd7f97     Deleted pod: calc-app-7fcffd7f97-sbld8
2m25s       Normal    ScalingReplicaSet              deployment/calc-app                Scaled down replica set calc-app-7fcffd7f97 from 2 to 1
2m24s       Normal    Killing                        pod/calc-app-7fcffd7f97-sbld8      Stopping container calc-app
2m23s       Normal    SuccessfulDelete               replicaset/calc-app-7fcffd7f97     Deleted pod: calc-app-7fcffd7f97-k4qrm
2m23s       Normal    ScalingReplicaSet              deployment/calc-app                Scaled down replica set calc-app-7fcffd7f97 from 1 to 0
2m15s       Normal    Killing                        pod/calc-app-5bb499b8b5-k96h4      Stopping container calc-app
2m15s       Normal    Started                        pod/calc-app-8559ffbf79-9q6nj      Started container calc-app
2m15s       Normal    Scheduled                      pod/calc-app-8559ffbf79-9q6nj      Successfully assigned k8s-homework-3/calc-app-8559ffbf79-9q6nj to minikube
2m15s       Normal    SuccessfulDelete               replicaset/calc-app-5bb499b8b5     Deleted pod: calc-app-5bb499b8b5-k96h4
2m15s       Normal    ScalingReplicaSet              deployment/calc-app                Scaled down replica set calc-app-5bb499b8b5 from 2 to 1
2m15s       Normal    SuccessfulCreate               replicaset/calc-app-8559ffbf79     Created pod: calc-app-8559ffbf79-9q6nj
2m15s       Normal    Pulled                         pod/calc-app-8559ffbf79-9q6nj      Container image "calc-app:v3" already present on machine
2m15s       Normal    Created                        pod/calc-app-8559ffbf79-9q6nj      Created container: calc-app
2m4s        Normal    Pulled                         pod/calc-app-7fcffd7f97-k4qrm      Container image "calc-app:v3" already present on machine
2m4s        Normal    Created                        pod/calc-app-7fcffd7f97-k4qrm      Created container: calc-app
2m3s        Normal    Killing                        pod/calc-app-7fcffd7f97-k4qrm      Stopping container calc-app
2m3s        Normal    Started                        pod/calc-app-7fcffd7f97-k4qrm      Started container calc-app
75s         Warning   Unhealthy                      pod/calc-app-8559ffbf79-9q6nj      Startup probe failed: Get "http://10.244.120.101:5000/health": dial tcp 10.244.120.101:5000: connect: connection refused
70s         Normal    Killing                        pod/calc-app-5bb499b8b5-nbhwb      Stopping container calc-app
70s         Normal    SuccessfulCreate               replicaset/calc-app-746d894b67     Created pod: calc-app-746d894b67-tktbn
70s         Normal    SuccessfulDelete               replicaset/calc-app-5bb499b8b5     Deleted pod: calc-app-5bb499b8b5-nbhwb
70s         Normal    Scheduled                      pod/calc-app-746d894b67-tktbn      Successfully assigned k8s-homework-3/calc-app-746d894b67-tktbn to minikube
68s         Normal    SuccessfulDelete               replicaset/calc-app-8559ffbf79     Deleted pod: calc-app-8559ffbf79-9q6nj
68s         Normal    Killing                        pod/calc-app-8559ffbf79-9q6nj      Stopping container calc-app
67s         Normal    Pulled                         pod/calc-app-746d894b67-tktbn      Container image "calc-app:v3" already present on machine
67s         Normal    Started                        pod/calc-app-746d894b67-tktbn      Started container calc-app
67s         Normal    Created                        pod/calc-app-746d894b67-tktbn      Created container: calc-app
52s         Normal    Started                        pod/calc-app-6f7c4cf95f-4g5mh      Started container calc-app
52s         Normal    Scheduled                      pod/calc-app-6f7c4cf95f-4g5mh      Successfully assigned k8s-homework-3/calc-app-6f7c4cf95f-4g5mh to minikube
52s         Normal    SuccessfulCreate               replicaset/calc-app-6f7c4cf95f     Created pod: calc-app-6f7c4cf95f-4g5mh
52s         Normal    Created                        pod/calc-app-6f7c4cf95f-4g5mh      Created container: calc-app
52s         Normal    Pulled                         pod/calc-app-6f7c4cf95f-4g5mh      Container image "calc-app:v3" already present on machine
50s         Warning   Unhealthy                      pod/calc-app-6f7c4cf95f-4g5mh      Readiness probe failed: Get "http://10.244.120.121:5000/ready": dial tcp 10.244.120.121:5000: connect: connection refused
49s         Normal    Killing                        pod/calc-app-746d894b67-tktbn      Stopping container calc-app
49s         Normal    SuccessfulDelete               replicaset/calc-app-746d894b67     Deleted pod: calc-app-746d894b67-tktbn
45s         Normal    Scheduled                      pod/calc-app-746d894b67-jz7l8      Successfully assigned k8s-homework-3/calc-app-746d894b67-jz7l8 to minikube
45s         Normal    SuccessfulCreate               replicaset/calc-app-746d894b67     Created pod: calc-app-746d894b67-jz7l8
44s         Normal    Scheduled                      pod/qos-besteffort                 Successfully assigned k8s-homework-3/qos-besteffort to minikube
44s         Normal    SuccessfulDelete               replicaset/calc-app-6f7c4cf95f     Deleted pod: calc-app-6f7c4cf95f-4g5mh
44s         Normal    Killing                        pod/calc-app-6f7c4cf95f-4g5mh      Stopping container calc-app
44s         Normal    Scheduled                      pod/qos-guaranteed                 Successfully assigned k8s-homework-3/qos-guaranteed to minikube
44s         Normal    Pulled                         pod/calc-app-746d894b67-jz7l8      Container image "calc-app:v3" already present on machine
44s         Normal    Created                        pod/calc-app-746d894b67-jz7l8      Created container: calc-app
44s         Normal    Started                        pod/calc-app-746d894b67-jz7l8      Started container calc-app
44s         Normal    Scheduled                      pod/qos-burstable                  Successfully assigned k8s-homework-3/qos-burstable to minikube
43s         Normal    Started                        pod/qos-guaranteed                 Started container calc-app
43s         Normal    Started                        pod/qos-besteffort                 Started container calc-app
43s         Normal    Pulled                         pod/qos-besteffort                 Container image "calc-app:v3" already present on machine
43s         Normal    Created                        pod/qos-besteffort                 Created container: calc-app
43s         Normal    Created                        pod/qos-burstable                  Created container: calc-app
43s         Normal    Pulled                         pod/qos-burstable                  Container image "calc-app:v3" already present on machine
43s         Normal    Pulled                         pod/qos-guaranteed                 Container image "calc-app:v3" already present on machine
43s         Normal    Created                        pod/qos-guaranteed                 Created container: calc-app
43s         Normal    Started                        pod/qos-burstable                  Started container calc-app
39s         Normal    Scheduled                      pod/calc-app-746d894b67-zjtgv      Successfully assigned k8s-homework-3/calc-app-746d894b67-zjtgv to minikube
39s         Normal    Pulled                         pod/calc-app-746d894b67-zjtgv      Container image "calc-app:v3" already present on machine
39s         Normal    SuccessfulCreate               replicaset/calc-app-d7495c677      Created pod: calc-app-d7495c677-f455f
39s         Normal    Created                        pod/calc-app-746d894b67-zjtgv      Created container: calc-app
39s         Normal    Started                        pod/calc-app-746d894b67-zjtgv      Started container calc-app
39s         Normal    Scheduled                      pod/calc-app-746d894b67-zr2c6      Successfully assigned k8s-homework-3/calc-app-746d894b67-zr2c6 to minikube
39s         Normal    SuccessfulCreate               replicaset/calc-app-746d894b67     Created pod: calc-app-746d894b67-zjtgv
39s         Normal    Scheduled                      pod/calc-app-d7495c677-f455f       Successfully assigned k8s-homework-3/calc-app-d7495c677-f455f to minikube
39s         Normal    Pulled                         pod/calc-app-d7495c677-f455f       Container image "calc-app:v3" already present on machine
39s         Normal    Created                        pod/calc-app-d7495c677-f455f       Created container: calc-app
39s         Normal    SuccessfulCreate               replicaset/calc-app-746d894b67     Created pod: calc-app-746d894b67-zr2c6
38s         Normal    Created                        pod/calc-app-746d894b67-zr2c6      Created container: calc-app
38s         Normal    SuccessfulCreate               replicaset/calc-app-d7495c677      Created pod: calc-app-d7495c677-s727m
38s         Normal    SuccessfulDelete               replicaset/calc-app-746d894b67     Deleted pod: calc-app-746d894b67-zjtgv
38s         Normal    Started                        pod/calc-app-746d894b67-zr2c6      Started container calc-app
38s         Normal    Pulled                         pod/calc-app-746d894b67-zr2c6      Container image "calc-app:v3" already present on machine
38s         Normal    Started                        pod/calc-app-d7495c677-f455f       Started container calc-app
38s         Normal    Scheduled                      pod/calc-app-d7495c677-s727m       Successfully assigned k8s-homework-3/calc-app-d7495c677-s727m to minikube
37s         Normal    Created                        pod/calc-app-d7495c677-s727m       Created container: calc-app
37s         Normal    Started                        pod/calc-app-d7495c677-s727m       Started container calc-app
37s         Normal    SuccessfulDelete               replicaset/calc-app-746d894b67     Deleted pod: calc-app-746d894b67-zr2c6
37s         Normal    Scheduled                      pod/calc-app-d7495c677-mmwv9       Successfully assigned k8s-homework-3/calc-app-d7495c677-mmwv9 to minikube
37s         Normal    Pulled                         pod/calc-app-d7495c677-s727m       Container image "calc-app:v3" already present on machine
37s         Normal    SuccessfulCreate               replicaset/calc-app-d7495c677      Created pod: calc-app-d7495c677-mmwv9
36s         Normal    Killing                        pod/calc-app-746d894b67-zjtgv      Stopping container calc-app
36s         Normal    Pulled                         pod/calc-app-d7495c677-mmwv9       Container image "calc-app:v3" already present on machine
36s         Normal    Created                        pod/calc-app-d7495c677-mmwv9       Created container: calc-app
36s         Normal    Started                        pod/calc-app-d7495c677-mmwv9       Started container calc-app
35s         Normal    Killing                        pod/calc-app-746d894b67-jz7l8      Stopping container calc-app
35s         Normal    SuccessfulDelete               replicaset/calc-app-746d894b67     Deleted pod: calc-app-746d894b67-jz7l8
35s         Normal    Scheduled                      pod/calc-app-74c695984-hkbbl       Successfully assigned k8s-homework-3/calc-app-74c695984-hkbbl to minikube
35s         Normal    Killing                        pod/calc-app-746d894b67-zr2c6      Stopping container calc-app
35s         Normal    SuccessfulDelete               replicaset/calc-app-d7495c677      Deleted pod: calc-app-d7495c677-mmwv9
35s         Normal    ScalingReplicaSet              deployment/calc-app                (combined from similar events): Scaled down replica set calc-app-d7495c677 from 3 to 2
35s         Normal    ScalingReplicaSet              deployment/calc-app                Scaled down replica set calc-app-746d894b67 from 1 to 0
35s         Normal    SuccessfulCreate               replicaset/calc-app-74c695984      Created pod: calc-app-74c695984-hkbbl
34s         Normal    Started                        pod/calc-app-74c695984-hkbbl       Started container calc-app
34s         Normal    Created                        pod/calc-app-74c695984-hkbbl       Created container: calc-app
34s         Normal    Pulled                         pod/calc-app-74c695984-hkbbl       Container image "calc-app:v3" already present on machine
33s         Normal    Killing                        pod/calc-app-d7495c677-mmwv9       Stopping container calc-app
29s         Normal    Killing                        pod/calc-app-d7495c677-f455f       Stopping container calc-app
29s         Normal    SuccessfulCreate               replicaset/calc-app-74c695984      Created pod: calc-app-74c695984-w6fnp
29s         Normal    SuccessfulDelete               replicaset/calc-app-d7495c677      Deleted pod: calc-app-d7495c677-f455f
29s         Normal    Scheduled                      pod/calc-app-74c695984-w6fnp       Successfully assigned k8s-homework-3/calc-app-74c695984-w6fnp to minikube
28s         Normal    Created                        pod/calc-app-74c695984-w6fnp       Created container: calc-app
28s         Normal    Started                        pod/calc-app-74c695984-w6fnp       Started container calc-app
28s         Normal    Pulled                         pod/calc-app-74c695984-w6fnp       Container image "calc-app:v3" already present on machine
24s         Warning   FailedGetResourceMetric        horizontalpodautoscaler/calc-app   failed to get cpu utilization: did not receive metrics for targeted pods (pods might be unready)
24s         Warning   FailedComputeMetricsReplicas   horizontalpodautoscaler/calc-app   invalid metrics (1 invalid out of 1), first error is: failed to get cpu resource metric value: failed to get cpu utilization: did not receive metrics for targeted pods (pods might be unready)
23s         Normal    SuccessfulDelete               replicaset/calc-app-d7495c677      Deleted pod: calc-app-d7495c677-s727m
23s         Normal    Killing                        pod/calc-app-d7495c677-s727m       Stopping container calc-app
9s          Warning   FailedGetResourceMetric        horizontalpodautoscaler/calc-app   failed to get cpu utilization: unable to get metrics for resource cpu: no metrics returned from resource metrics API
9s          Warning   FailedComputeMetricsReplicas   horizontalpodautoscaler/calc-app   invalid metrics (1 invalid out of 1), first error is: failed to get cpu resource metric value: failed to get cpu utilization: unable to get metrics for resource cpu: no metrics returned from resource metrics API
7s          Normal    Killing                        pod/calc-app-74c695984-hkbbl       Container calc-app failed liveness probe, will be restarted
7s          Warning   Unhealthy                      pod/calc-app-74c695984-hkbbl       Liveness probe failed: Get "http://10.244.120.72:5000/health": context deadline exceeded (Client.Timeout exceeded while awaiting headers)
```

Испытательный namespace: `k8s-homework-3`. Ниже — фактические команды и их выводы; ненулевой exit означает ошибку или ожидаемый отказ при эксперименте.

```text
$ kubectl -n k8s-homework-3 get pods,hpa
NAME                           READY   STATUS    RESTARTS   AGE
pod/calc-app-74c695984-hkbbl   1/1     Running   0          53s
pod/calc-app-74c695984-w6fnp   1/1     Running   0          47s
pod/qos-besteffort             1/1     Running   0          62s
pod/qos-burstable              1/1     Running   0          62s
pod/qos-guaranteed             1/1     Running   0          62s

NAME                                           REFERENCE             TARGETS              MINPODS   MAXPODS   REPLICAS   AGE
horizontalpodautoscaler.autoscaling/calc-app   Deployment/calc-app   cpu: <unknown>/50%   2         4         2          57s
```

```text
$ kubectl -n k8s-homework-3 top pods (exit 1)
error: metrics not available yet
```

```text
$ kubectl -n k8s-homework-3 get endpoints
Warning: v1 Endpoints is deprecated in v1.33+; use discovery.k8s.io/v1 EndpointSlice
NAME           ENDPOINTS                               AGE
calc-service   10.244.120.72:5000,10.244.120.75:5000   3m21s
```

```text
$ kubectl -n k8s-homework-3 get hpa
NAME       REFERENCE             TARGETS              MINPODS   MAXPODS   REPLICAS   AGE
calc-app   Deployment/calc-app   cpu: <unknown>/50%   2         4         2          78s
```

```text
$ kubectl -n k8s-homework-3 top pods
NAME                       CPU(cores)   MEMORY(bytes)   
calc-app-74c695984-w6fnp   4m           21Mi            
qos-besteffort             1m           21Mi            
qos-burstable              1m           21Mi            
qos-guaranteed             1m           21Mi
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
NAME       REFERENCE             TARGETS              MINPODS   MAXPODS   REPLICAS   AGE
calc-app   Deployment/calc-app   cpu: <unknown>/50%   2         4         2          98s
```

```text
$ kubectl -n k8s-homework-3 top pods
NAME                       CPU(cores)   MEMORY(bytes)   
calc-app-74c695984-w6fnp   4m           21Mi            
qos-besteffort             1m           21Mi            
qos-burstable              1m           21Mi            
qos-guaranteed             1m           21Mi
```

```text
$ kubectl -n k8s-homework-3 get pods
NAME                       READY   STATUS    RESTARTS      AGE
calc-app-74c695984-hkbbl   1/1     Running   1 (36s ago)   94s
calc-app-74c695984-w6fnp   1/1     Running   0             88s
qos-besteffort             1/1     Running   0             103s
qos-burstable              1/1     Running   0             103s
qos-guaranteed             1/1     Running   0             103s
```

```text
$ kubectl -n k8s-homework-3 get hpa
NAME       REFERENCE             TARGETS              MINPODS   MAXPODS   REPLICAS   AGE
calc-app   Deployment/calc-app   cpu: <unknown>/50%   2         4         2          118s
```

```text
$ kubectl -n k8s-homework-3 top pods
NAME                       CPU(cores)   MEMORY(bytes)   
calc-app-74c695984-w6fnp   4m           21Mi            
qos-besteffort             1m           21Mi            
qos-burstable              1m           21Mi            
qos-guaranteed             1m           21Mi
```

```text
$ kubectl -n k8s-homework-3 get pods
NAME                       READY   STATUS    RESTARTS      AGE
calc-app-74c695984-hkbbl   1/1     Running   1 (56s ago)   114s
calc-app-74c695984-w6fnp   1/1     Running   0             108s
qos-besteffort             1/1     Running   0             2m3s
qos-burstable              1/1     Running   0             2m3s
qos-guaranteed             1/1     Running   0             2m3s
```

```text
$ kubectl -n k8s-homework-3 get hpa
NAME       REFERENCE             TARGETS        MINPODS   MAXPODS   REPLICAS   AGE
calc-app   Deployment/calc-app   cpu: 39%/50%   2         4         2          2m18s
```

```text
$ kubectl -n k8s-homework-3 top pods
NAME                       CPU(cores)   MEMORY(bytes)   
calc-app-74c695984-hkbbl   4m           21Mi            
calc-app-74c695984-w6fnp   39m          21Mi            
qos-besteffort             1m           21Mi            
qos-burstable              1m           21Mi            
qos-guaranteed             1m           21Mi
```

```text
$ kubectl -n k8s-homework-3 get pods
NAME                       READY   STATUS    RESTARTS      AGE
calc-app-74c695984-hkbbl   1/1     Running   1 (76s ago)   2m14s
calc-app-74c695984-w6fnp   1/1     Running   0             2m8s
qos-besteffort             1/1     Running   0             2m23s
qos-burstable              1/1     Running   0             2m23s
qos-guaranteed             1/1     Running   0             2m23s
```

Испытательный namespace: `k8s-homework-3`. Ниже — фактические команды и их выводы; ненулевой exit означает ошибку или ожидаемый отказ при эксперименте.

```text
$ kubectl -n k8s-homework-3 exec calc-app-74c695984-hkbbl -- python -c import urllib.request; print(urllib.request.urlopen('http://127.0.0.1:5000/ready/off', timeout=6).read().decode())
{"ready":false}
```

```text
$ kubectl -n k8s-homework-3 get endpoints
Warning: v1 Endpoints is deprecated in v1.33+; use discovery.k8s.io/v1 EndpointSlice
NAME           ENDPOINTS                               AGE
calc-service   10.244.120.72:5000,10.244.120.75:5000   5m51s
```

```text
$ kubectl -n k8s-homework-3 exec calc-app-74c695984-hkbbl -- python -c import urllib.request; print(urllib.request.urlopen('http://127.0.0.1:5000/ready/on', timeout=6).read().decode())
{"ready":true}
```

```text
$ kubectl -n k8s-homework-3 get endpoints
Warning: v1 Endpoints is deprecated in v1.33+; use discovery.k8s.io/v1 EndpointSlice
NAME           ENDPOINTS                               AGE
calc-service   10.244.120.72:5000,10.244.120.75:5000   5m59s
```

```text
$ kubectl -n k8s-homework-3 top pods
NAME                       CPU(cores)   MEMORY(bytes)   
calc-app-74c695984-hkbbl   2m           21Mi            
calc-app-74c695984-w6fnp   2m           21Mi            
qos-besteffort             1m           21Mi            
qos-burstable              1m           21Mi            
qos-guaranteed             1m           21Mi
```

```text
$ kubectl -n k8s-homework-3 get hpa
NAME       REFERENCE             TARGETS       MINPODS   MAXPODS   REPLICAS   AGE
calc-app   Deployment/calc-app   cpu: 2%/50%   2         4         2          3m54s
```

```text
$ kubectl -n k8s-homework-3 get pods -l app=calc-app
NAME                       READY   STATUS    RESTARTS        AGE
calc-app-74c695984-hkbbl   1/1     Running   1 (2m52s ago)   3m50s
calc-app-74c695984-w6fnp   1/1     Running   0               3m44s
```

```text
$ kubectl -n k8s-homework-3 top pods
NAME                       CPU(cores)   MEMORY(bytes)   
calc-app-74c695984-hkbbl   162m         24Mi            
calc-app-74c695984-w6fnp   127m         24Mi            
qos-besteffort             1m           21Mi            
qos-burstable              1m           21Mi            
qos-guaranteed             1m           21Mi
```

```text
$ kubectl -n k8s-homework-3 get hpa
NAME       REFERENCE             TARGETS       MINPODS   MAXPODS   REPLICAS   AGE
calc-app   Deployment/calc-app   cpu: 2%/50%   2         4         2          4m12s
```

```text
$ kubectl -n k8s-homework-3 get pods -l app=calc-app
NAME                       READY   STATUS    RESTARTS        AGE
calc-app-74c695984-hkbbl   1/1     Running   1 (3m10s ago)   4m8s
calc-app-74c695984-w6fnp   1/1     Running   0               4m2s
```

```text
$ kubectl -n k8s-homework-3 top pods
NAME                       CPU(cores)   MEMORY(bytes)   
calc-app-74c695984-hkbbl   162m         24Mi            
calc-app-74c695984-w6fnp   127m         24Mi            
qos-besteffort             1m           21Mi            
qos-burstable              1m           21Mi            
qos-guaranteed             1m           21Mi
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

```text
$ kubectl -n k8s-homework-3 top pods
NAME                       CPU(cores)   MEMORY(bytes)   
calc-app-74c695984-hkbbl   162m         24Mi            
calc-app-74c695984-w6fnp   127m         24Mi            
qos-besteffort             1m           21Mi            
qos-burstable              1m           21Mi            
qos-guaranteed             1m           21Mi
```

```text
$ kubectl -n k8s-homework-3 get hpa
NAME       REFERENCE             TARGETS         MINPODS   MAXPODS   REPLICAS   AGE
calc-app   Deployment/calc-app   cpu: 144%/50%   2         4         4          4m49s
```

```text
$ kubectl -n k8s-homework-3 get pods -l app=calc-app
NAME                       READY   STATUS    RESTARTS        AGE
calc-app-74c695984-hkbbl   1/1     Running   1 (3m47s ago)   4m45s
calc-app-74c695984-hvc4n   1/1     Running   0               34s
calc-app-74c695984-mvl5f   1/1     Running   0               34s
calc-app-74c695984-w6fnp   1/1     Running   0               4m39s
```

Испытательный namespace: `k8s-homework-3-strategy`. Ниже — фактические команды и их выводы; ненулевой exit означает ошибку или ожидаемый отказ при эксперименте.

```text
$ kubectl create namespace k8s-homework-3-strategy
namespace/k8s-homework-3-strategy created
```

Манифест `templates/deployment-readiness.yaml`

```text
$ kubectl -n k8s-homework-3-strategy apply -f -
deployment.apps/calc-app created
```

Манифест `templates/service.yaml`

```text
$ kubectl -n k8s-homework-3-strategy apply -f -
service/calc-service created
```

```text
$ kubectl -n k8s-homework-3-strategy rollout status deployment/calc-app --timeout=150s
Waiting for deployment "calc-app" rollout to finish: 0 of 2 updated replicas are available...
Waiting for deployment "calc-app" rollout to finish: 1 of 2 updated replicas are available...
deployment "calc-app" successfully rolled out
```

```text
$ kubectl -n k8s-homework-3-strategy set env deploy/calc-app STARTUP_DELAY=10
deployment.apps/calc-app env updated
```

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
$ kubectl -n k8s-homework-3-strategy rollout status deployment/calc-app --timeout=150s
Waiting for deployment "calc-app" rollout to finish: 1 out of 2 new replicas have been updated...
Waiting for deployment "calc-app" rollout to finish: 1 out of 2 new replicas have been updated...
Waiting for deployment "calc-app" rollout to finish: 1 out of 2 new replicas have been updated...
Waiting for deployment "calc-app" rollout to finish: 1 old replicas are pending termination...
Waiting for deployment "calc-app" rollout to finish: 1 old replicas are pending termination...
deployment "calc-app" successfully rolled out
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

```text
$ kubectl -n k8s-homework-3-strategy patch deploy/calc-app --type=merge -p {"spec": {"strategy": {"type": "Recreate", "rollingUpdate": null}}}
deployment.apps/calc-app patched
```

```text
$ kubectl -n k8s-homework-3-strategy set env deploy/calc-app APP_VERSION=2
deployment.apps/calc-app env updated
```

```text
$ kubectl -n k8s-homework-3-strategy get pods,endpoints
Warning: v1 Endpoints is deprecated in v1.33+; use discovery.k8s.io/v1 EndpointSlice
NAME                            READY   STATUS        RESTARTS   AGE
pod/calc-app-5bb499b8b5-gdtnn   1/1     Terminating   0          29s
pod/calc-app-5bb499b8b5-nfp5x   1/1     Terminating   0          29s
pod/calc-app-5f4b55588b-77jfv   1/1     Terminating   0          27s
pod/calc-app-5f4b55588b-lp9bp   1/1     Terminating   0          14s

NAME                     ENDPOINTS   AGE
endpoints/calc-service   <none>      29s
```

```text
$ kubectl -n k8s-homework-3-strategy rollout status deployment/calc-app --timeout=150s
Waiting for deployment "calc-app" rollout to finish: 0 out of 2 new replicas have been updated...
Waiting for deployment "calc-app" rollout to finish: 0 out of 2 new replicas have been updated...
Waiting for deployment "calc-app" rollout to finish: 0 out of 2 new replicas have been updated...
Waiting for deployment "calc-app" rollout to finish: 0 of 2 updated replicas are available...
Waiting for deployment "calc-app" rollout to finish: 1 of 2 updated replicas are available...
deployment "calc-app" successfully rolled out
```

```text
$ kubectl -n k8s-homework-3-strategy rollout history deploy/calc-app
deployment.apps/calc-app 
REVISION  CHANGE-CAUSE
1         <none>
2         <none>
3         <none>
```

```text
$ kubectl -n k8s-homework-3-strategy rollout undo deploy/calc-app
Warning: resource deployments/calc-app was previously managed with 'kubectl apply'. Rolling back will not update the kubectl.kubernetes.io/last-applied-configuration annotation, which may cause unexpected behavior on future 'kubectl apply' operations. Consider using 'kubectl apply' with your previous configuration file instead.
deployment.apps/calc-app rolled back
```

```text
$ kubectl -n k8s-homework-3-strategy rollout status deployment/calc-app --timeout=150s
Waiting for deployment "calc-app" rollout to finish: 0 out of 2 new replicas have been updated...
Waiting for deployment "calc-app" rollout to finish: 0 out of 2 new replicas have been updated...
Waiting for deployment "calc-app" rollout to finish: 0 of 2 updated replicas are available...
Waiting for deployment "calc-app" rollout to finish: 1 of 2 updated replicas are available...
deployment "calc-app" successfully rolled out
```

```text
$ kubectl -n k8s-homework-3-strategy exec deploy/calc-app -- python -c import urllib.request; print(urllib.request.urlopen('http://127.0.0.1:5000/config', timeout=6).read().decode())
{"app_name":"calc-app","app_version":"1","hostname":"calc-app-5f4b55588b-ql4jq","pid":1,"startup_delay":10}
```

```text
$ kubectl -n k8s-homework-3-strategy rollout undo deploy/calc-app
Warning: resource deployments/calc-app was previously managed with 'kubectl apply'. Rolling back will not update the kubectl.kubernetes.io/last-applied-configuration annotation, which may cause unexpected behavior on future 'kubectl apply' operations. Consider using 'kubectl apply' with your previous configuration file instead.
deployment.apps/calc-app rolled back
```

```text
$ kubectl -n k8s-homework-3-strategy rollout status deployment/calc-app --timeout=150s
Waiting for deployment "calc-app" rollout to finish: 0 out of 2 new replicas have been updated...
Waiting for deployment "calc-app" rollout to finish: 0 out of 2 new replicas have been updated...
Waiting for deployment "calc-app" rollout to finish: 0 of 2 updated replicas are available...
Waiting for deployment "calc-app" rollout to finish: 1 of 2 updated replicas are available...
deployment "calc-app" successfully rolled out
```

```text
$ kubectl -n k8s-homework-3-strategy exec deploy/calc-app -- python -c import urllib.request; print(urllib.request.urlopen('http://127.0.0.1:5000/config', timeout=6).read().decode())
{"app_name":"calc-app","app_version":"2","hostname":"calc-app-5c8f4f86d9-f5bpx","pid":1,"startup_delay":10}
```

```text
$ kubectl -n k8s-homework-3-strategy patch deploy/calc-app --type=merge -p {"spec": {"strategy": {"type": "RollingUpdate", "rollingUpdate": {"maxUnavailable": 0, "maxSurge": 1}}}}
deployment.apps/calc-app patched
```

Манифест `templates/deployment-liveness.yaml`

```text
$ kubectl -n k8s-homework-3-strategy apply -f -
deployment.apps/calc-app configured
```

```text
$ kubectl -n k8s-homework-3-strategy rollout status deployment/calc-app --timeout=150s
Waiting for deployment "calc-app" rollout to finish: 0 out of 1 new replicas have been updated...
Waiting for deployment "calc-app" rollout to finish: 0 out of 1 new replicas have been updated...
Waiting for deployment "calc-app" rollout to finish: 1 old replicas are pending termination...
Waiting for deployment "calc-app" rollout to finish: 1 old replicas are pending termination...
deployment "calc-app" successfully rolled out
```

```text
$ kubectl -n k8s-homework-3-strategy patch deploy/calc-app --type=json -p [{"op":"replace","path":"/spec/template/spec/containers/0/livenessProbe/httpGet/path","value":"/healthz"}]
deployment.apps/calc-app patched
```

```text
$ kubectl -n k8s-homework-3-strategy get events --sort-by=.lastTimestamp
LAST SEEN   TYPE      REASON              OBJECT                           MESSAGE
3m3s        Normal    SuccessfulCreate    replicaset/calc-app-5bb499b8b5   Created pod: calc-app-5bb499b8b5-nfp5x
3m3s        Normal    Pulled              pod/calc-app-5bb499b8b5-gdtnn    Container image "calc-app:v3" already present on machine
3m3s        Normal    Created             pod/calc-app-5bb499b8b5-gdtnn    Created container: calc-app
3m3s        Normal    Started             pod/calc-app-5bb499b8b5-gdtnn    Started container calc-app
3m3s        Normal    Scheduled           pod/calc-app-5bb499b8b5-gdtnn    Successfully assigned k8s-homework-3-strategy/calc-app-5bb499b8b5-gdtnn to minikube
3m3s        Normal    Scheduled           pod/calc-app-5bb499b8b5-nfp5x    Successfully assigned k8s-homework-3-strategy/calc-app-5bb499b8b5-nfp5x to minikube
3m3s        Normal    Pulled              pod/calc-app-5bb499b8b5-nfp5x    Container image "calc-app:v3" already present on machine
3m3s        Normal    Created             pod/calc-app-5bb499b8b5-nfp5x    Created container: calc-app
3m3s        Normal    Started             pod/calc-app-5bb499b8b5-nfp5x    Started container calc-app
3m3s        Normal    ScalingReplicaSet   deployment/calc-app              Scaled up replica set calc-app-5bb499b8b5 from 0 to 2
3m3s        Normal    SuccessfulCreate    replicaset/calc-app-5bb499b8b5   Created pod: calc-app-5bb499b8b5-gdtnn
3m1s        Normal    ScalingReplicaSet   deployment/calc-app              Scaled up replica set calc-app-5f4b55588b from 0 to 1
3m1s        Normal    Scheduled           pod/calc-app-5f4b55588b-77jfv    Successfully assigned k8s-homework-3-strategy/calc-app-5f4b55588b-77jfv to minikube
3m1s        Normal    SuccessfulCreate    replicaset/calc-app-5f4b55588b   Created pod: calc-app-5f4b55588b-77jfv
3m          Normal    Pulled              pod/calc-app-5f4b55588b-77jfv    Container image "calc-app:v3" already present on machine
3m          Normal    Created             pod/calc-app-5f4b55588b-77jfv    Created container: calc-app
3m          Normal    Started             pod/calc-app-5f4b55588b-77jfv    Started container calc-app
2m53s       Warning   Unhealthy           pod/calc-app-5f4b55588b-77jfv    Readiness probe failed: Get "http://10.244.120.82:5000/ready": dial tcp 10.244.120.82:5000: connect: connection refused
2m50s       Warning   Unhealthy           pod/calc-app-5f4b55588b-77jfv    Liveness probe failed: Get "http://10.244.120.82:5000/health": dial tcp 10.244.120.82:5000: connect: connection refused
2m48s       Normal    Scheduled           pod/calc-app-5f4b55588b-lp9bp    Successfully assigned k8s-homework-3-strategy/calc-app-5f4b55588b-lp9bp to minikube
2m48s       Normal    SuccessfulDelete    replicaset/calc-app-5bb499b8b5   Deleted pod: calc-app-5bb499b8b5-gdtnn
2m48s       Normal    SuccessfulCreate    replicaset/calc-app-5f4b55588b   Created pod: calc-app-5f4b55588b-lp9bp
2m48s       Normal    Killing             pod/calc-app-5bb499b8b5-gdtnn    Stopping container calc-app
2m48s       Normal    ScalingReplicaSet   deployment/calc-app              Scaled up replica set calc-app-5f4b55588b from 1 to 2
2m48s       Normal    ScalingReplicaSet   deployment/calc-app              Scaled down replica set calc-app-5bb499b8b5 from 2 to 1
2m47s       Normal    Started             pod/calc-app-5f4b55588b-lp9bp    Started container calc-app
2m47s       Normal    Created             pod/calc-app-5f4b55588b-lp9bp    Created container: calc-app
2m47s       Normal    Pulled              pod/calc-app-5f4b55588b-lp9bp    Container image "calc-app:v3" already present on machine
2m40s       Warning   Unhealthy           pod/calc-app-5f4b55588b-lp9bp    Readiness probe failed: Get "http://10.244.120.99:5000/ready": dial tcp 10.244.120.99:5000: connect: connection refused
2m37s       Warning   Unhealthy           pod/calc-app-5f4b55588b-lp9bp    Liveness probe failed: Get "http://10.244.120.99:5000/health": dial tcp 10.244.120.99:5000: connect: connection refused
2m35s       Normal    SuccessfulDelete    replicaset/calc-app-5f4b55588b   Deleted pod: calc-app-5f4b55588b-77jfv
2m35s       Normal    ScalingReplicaSet   deployment/calc-app              Scaled down replica set calc-app-5bb499b8b5 from 1 to 0
2m35s       Normal    SuccessfulDelete    replicaset/calc-app-5f4b55588b   Deleted pod: calc-app-5f4b55588b-lp9bp
2m35s       Normal    Killing             pod/calc-app-5f4b55588b-lp9bp    Stopping container calc-app
2m35s       Normal    Killing             pod/calc-app-5bb499b8b5-nfp5x    Stopping container calc-app
2m35s       Normal    SuccessfulDelete    replicaset/calc-app-5bb499b8b5   Deleted pod: calc-app-5bb499b8b5-nfp5x
2m35s       Normal    Killing             pod/calc-app-5f4b55588b-77jfv    Stopping container calc-app
2m3s        Normal    SuccessfulCreate    replicaset/calc-app-5c8f4f86d9   Created pod: calc-app-5c8f4f86d9-hwhrj
2m3s        Normal    Started             pod/calc-app-5c8f4f86d9-wft7c    Started container calc-app
2m3s        Normal    Pulled              pod/calc-app-5c8f4f86d9-hwhrj    Container image "calc-app:v3" already present on machine
2m3s        Normal    Created             pod/calc-app-5c8f4f86d9-hwhrj    Created container: calc-app
2m3s        Normal    SuccessfulCreate    replicaset/calc-app-5c8f4f86d9   Created pod: calc-app-5c8f4f86d9-wft7c
2m3s        Normal    Created             pod/calc-app-5c8f4f86d9-wft7c    Created container: calc-app
2m3s        Normal    Started             pod/calc-app-5c8f4f86d9-hwhrj    Started container calc-app
2m3s        Normal    Pulled              pod/calc-app-5c8f4f86d9-wft7c    Container image "calc-app:v3" already present on machine
2m3s        Normal    Scheduled           pod/calc-app-5c8f4f86d9-wft7c    Successfully assigned k8s-homework-3-strategy/calc-app-5c8f4f86d9-wft7c to minikube
2m3s        Normal    Scheduled           pod/calc-app-5c8f4f86d9-hwhrj    Successfully assigned k8s-homework-3-strategy/calc-app-5c8f4f86d9-hwhrj to minikube
116s        Warning   Unhealthy           pod/calc-app-5c8f4f86d9-wft7c    Readiness probe failed: Get "http://10.244.120.119:5000/ready": dial tcp 10.244.120.119:5000: connect: connection refused
115s        Warning   Unhealthy           pod/calc-app-5c8f4f86d9-hwhrj    Readiness probe failed: Get "http://10.244.120.79:5000/ready": dial tcp 10.244.120.79:5000: connect: connection refused
113s        Warning   Unhealthy           pod/calc-app-5c8f4f86d9-wft7c    Liveness probe failed: Get "http://10.244.120.119:5000/health": dial tcp 10.244.120.119:5000: connect: connection refused
113s        Warning   Unhealthy           pod/calc-app-5c8f4f86d9-hwhrj    Liveness probe failed: Get "http://10.244.120.79:5000/health": dial tcp 10.244.120.79:5000: connect: connection refused
110s        Normal    SuccessfulDelete    replicaset/calc-app-5c8f4f86d9   Deleted pod: calc-app-5c8f4f86d9-hwhrj
110s        Normal    ScalingReplicaSet   deployment/calc-app              Scaled down replica set calc-app-5c8f4f86d9 from 2 to 0
110s        Normal    Killing             pod/calc-app-5c8f4f86d9-wft7c    Stopping container calc-app
110s        Normal    Killing             pod/calc-app-5c8f4f86d9-hwhrj    Stopping container calc-app
110s        Normal    SuccessfulDelete    replicaset/calc-app-5c8f4f86d9   Deleted pod: calc-app-5c8f4f86d9-wft7c
79s         Normal    Pulled              pod/calc-app-5f4b55588b-ql4jq    Container image "calc-app:v3" already present on machine
79s         Normal    SuccessfulCreate    replicaset/calc-app-5f4b55588b   Created pod: calc-app-5f4b55588b-rz8nh
79s         Normal    ScalingReplicaSet   deployment/calc-app              Scaled up replica set calc-app-5f4b55588b from 0 to 2
79s         Normal    SuccessfulCreate    replicaset/calc-app-5f4b55588b   Created pod: calc-app-5f4b55588b-ql4jq
79s         Normal    Scheduled           pod/calc-app-5f4b55588b-ql4jq    Successfully assigned k8s-homework-3-strategy/calc-app-5f4b55588b-ql4jq to minikube
79s         Normal    Scheduled           pod/calc-app-5f4b55588b-rz8nh    Successfully assigned k8s-homework-3-strategy/calc-app-5f4b55588b-rz8nh to minikube
79s         Normal    Created             pod/calc-app-5f4b55588b-ql4jq    Created container: calc-app
78s         Normal    Started             pod/calc-app-5f4b55588b-rz8nh    Started container calc-app
78s         Normal    Created             pod/calc-app-5f4b55588b-rz8nh    Created container: calc-app
78s         Normal    Pulled              pod/calc-app-5f4b55588b-rz8nh    Container image "calc-app:v3" already present on machine
78s         Normal    Started             pod/calc-app-5f4b55588b-ql4jq    Started container calc-app
71s         Warning   Unhealthy           pod/calc-app-5f4b55588b-rz8nh    Readiness probe failed: Get "http://10.244.120.91:5000/ready": dial tcp 10.244.120.91:5000: connect: connection refused
71s         Warning   Unhealthy           pod/calc-app-5f4b55588b-ql4jq    Readiness probe failed: Get "http://10.244.120.86:5000/ready": dial tcp 10.244.120.86:5000: connect: connection refused
69s         Warning   Unhealthy           pod/calc-app-5f4b55588b-ql4jq    Liveness probe failed: Get "http://10.244.120.86:5000/health": dial tcp 10.244.120.86:5000: connect: connection refused
69s         Warning   Unhealthy           pod/calc-app-5f4b55588b-rz8nh    Liveness probe failed: Get "http://10.244.120.91:5000/health": dial tcp 10.244.120.91:5000: connect: connection refused
66s         Normal    Killing             pod/calc-app-5f4b55588b-ql4jq    Stopping container calc-app
66s         Normal    ScalingReplicaSet   deployment/calc-app              Scaled down replica set calc-app-5f4b55588b from 2 to 0
66s         Normal    SuccessfulDelete    replicaset/calc-app-5f4b55588b   Deleted pod: calc-app-5f4b55588b-rz8nh
66s         Normal    Killing             pod/calc-app-5f4b55588b-rz8nh    Stopping container calc-app
66s         Normal    SuccessfulDelete    replicaset/calc-app-5f4b55588b   Deleted pod: calc-app-5f4b55588b-ql4jq
35s         Normal    SuccessfulCreate    replicaset/calc-app-5c8f4f86d9   Created pod: calc-app-5c8f4f86d9-f5bpx
35s         Normal    Scheduled           pod/calc-app-5c8f4f86d9-f5bpx    Successfully assigned k8s-homework-3-strategy/calc-app-5c8f4f86d9-f5bpx to minikube
35s         Normal    ScalingReplicaSet   deployment/calc-app              Scaled up replica set calc-app-5c8f4f86d9 from 0 to 2
35s         Normal    SuccessfulCreate    replicaset/calc-app-5c8f4f86d9   Created pod: calc-app-5c8f4f86d9-v5cgn
35s         Normal    Scheduled           pod/calc-app-5c8f4f86d9-v5cgn    Successfully assigned k8s-homework-3-strategy/calc-app-5c8f4f86d9-v5cgn to minikube
34s         Normal    Created             pod/calc-app-5c8f4f86d9-v5cgn    Created container: calc-app
34s         Normal    Pulled              pod/calc-app-5c8f4f86d9-f5bpx    Container image "calc-app:v3" already present on machine
34s         Normal    Started             pod/calc-app-5c8f4f86d9-f5bpx    Started container calc-app
34s         Normal    Started             pod/calc-app-5c8f4f86d9-v5cgn    Started container calc-app
34s         Normal    Created             pod/calc-app-5c8f4f86d9-f5bpx    Created container: calc-app
34s         Normal    Pulled              pod/calc-app-5c8f4f86d9-v5cgn    Container image "calc-app:v3" already present on machine
28s         Warning   Unhealthy           pod/calc-app-5c8f4f86d9-f5bpx    Readiness probe failed: Get "http://10.244.120.73:5000/ready": dial tcp 10.244.120.73:5000: connect: connection refused
28s         Warning   Unhealthy           pod/calc-app-5c8f4f86d9-v5cgn    Readiness probe failed: Get "http://10.244.120.109:5000/ready": dial tcp 10.244.120.109:5000: connect: connection refused
24s         Warning   Unhealthy           pod/calc-app-5c8f4f86d9-f5bpx    Liveness probe failed: Get "http://10.244.120.73:5000/health": dial tcp 10.244.120.73:5000: connect: connection refused
24s         Warning   Unhealthy           pod/calc-app-5c8f4f86d9-v5cgn    Liveness probe failed: Get "http://10.244.120.109:5000/health": dial tcp 10.244.120.109:5000: connect: connection refused
22s         Normal    Started             pod/calc-app-6847575788-lpdbp    Started container calc-app
22s         Normal    Created             pod/calc-app-6847575788-lpdbp    Created container: calc-app
22s         Normal    Scheduled           pod/calc-app-79999c49c4-pvrkd    Successfully assigned k8s-homework-3-strategy/calc-app-79999c49c4-pvrkd to minikube
22s         Normal    Scheduled           pod/calc-app-6847575788-lpdbp    Successfully assigned k8s-homework-3-strategy/calc-app-6847575788-lpdbp to minikube
22s         Normal    Pulled              pod/calc-app-6847575788-lpdbp    Container image "calc-app:v3" already present on machine
22s         Normal    Killing             pod/calc-app-5c8f4f86d9-v5cgn    Stopping container calc-app
22s         Normal    SuccessfulDelete    replicaset/calc-app-5c8f4f86d9   Deleted pod: calc-app-5c8f4f86d9-v5cgn
22s         Normal    SuccessfulDelete    replicaset/calc-app-5c8f4f86d9   Deleted pod: calc-app-5c8f4f86d9-f5bpx
22s         Normal    Killing             pod/calc-app-5c8f4f86d9-f5bpx    Stopping container calc-app
22s         Normal    SuccessfulCreate    replicaset/calc-app-79999c49c4   Created pod: calc-app-79999c49c4-pvrkd
22s         Normal    SuccessfulCreate    replicaset/calc-app-6847575788   Created pod: calc-app-6847575788-lpdbp
21s         Normal    SuccessfulDelete    replicaset/calc-app-6847575788   Deleted pod: calc-app-6847575788-lpdbp
21s         Normal    Started             pod/calc-app-79999c49c4-pvrkd    Started container calc-app
21s         Normal    Created             pod/calc-app-79999c49c4-pvrkd    Created container: calc-app
21s         Normal    Pulled              pod/calc-app-79999c49c4-pvrkd    Container image "calc-app:v3" already present on machine
21s         Normal    ScalingReplicaSet   deployment/calc-app              (combined from similar events): Scaled down replica set calc-app-6847575788 from 1 to 0
20s         Normal    Killing             pod/calc-app-6847575788-lpdbp    Stopping container calc-app
11s         Warning   Unhealthy           pod/calc-app-79999c49c4-pvrkd    Liveness probe failed: Get "http://10.244.120.67:5000/healthz": dial tcp 10.244.120.67:5000: connect: connection refused
6s          Normal    Killing             pod/calc-app-79999c49c4-pvrkd    Container calc-app failed liveness probe, will be restarted
6s          Warning   Unhealthy           pod/calc-app-79999c49c4-pvrkd    Liveness probe failed: HTTP probe failed with statuscode: 404
```

Манифест `templates/deployment-liveness.yaml`

```text
$ kubectl -n k8s-homework-3-strategy apply -f -
deployment.apps/calc-app configured
```

```text
$ kubectl -n k8s-homework-3-strategy rollout status deployment/calc-app --timeout=150s
Waiting for deployment "calc-app" rollout to finish: 1 old replicas are pending termination...
Waiting for deployment "calc-app" rollout to finish: 1 old replicas are pending termination...
deployment "calc-app" successfully rolled out
```
