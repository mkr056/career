RBAC (Role-Based Access Control, управление доступом на основе ролей) включён по умолчанию во всех современных дистрибутивах Kubernetes и работает по принципу «запрещено всё, что не разрешено явно»: только что созданный сервис-аккаунт (ServiceAccount) не может прочитать даже список подов в собственном пространстве имён. Поэтому задача инженера — не включить RBAC, а выдать минимально достаточные права конкретному пользователю или процессу. Права выдаются через роли, а не напрямую субъектам: это стандартный способ разграничить, кто может читать поды, кто — создавать деплойменты, а кто — вообще ничего не трогать.

RBAC в Kubernetes строится на четырёх ресурсах (объектах):
- Role — набор разрешений, действующий внутри одного пространства имён. Если вы создали `Role` в namespace `staging`, она не даёт никаких прав в `production`.
- ClusterRole — то же самое, но без привязки к namespace. Используется для кластерных ресурсов (узлы, persistent volumes, namespaces) или когда одни и те же права нужны во всех пространствах имён сразу.
- RoleBinding — связывает `Role` или `ClusterRole` с конкретным субъектом (пользователем, группой или ServiceAccount) внутри одного namespace.
- ClusterRoleBinding — связывает `ClusterRole` с субъектом на уровне всего кластера.

Создадим роль, которая позволяет только читать поды в namespace `dev`:

```
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  namespace: dev
  name: pod-reader
rules:
- apiGroups: [""]
  resources: ["pods"]
  verbs: ["get", "list", "watch"]
```

Теперь привяжем эту роль к пользователю `alice`:
```
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: read-pods-binding
  namespace: dev
subjects:
- kind: User
  name: alice
  apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

После применения этих манифестов `alice` сможет выполнять `kubectl get pods -n dev`, но не сможет удалять поды или работать с другими ресурсами.

Если нужно дать права на ресурсы, которые не принадлежат ни одному namespace, используют `ClusterRole` + `ClusterRoleBinding`. Например, оператор мониторинга должен читать метрики со всех узлов кластера:

```
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: monitoring-binding
subjects:
- kind: ServiceAccount
  name: prometheus
  namespace: monitoring
roleRef:
  kind: ClusterRole
  name: cluster-reader
  apiGroup: rbac.authorization.k8s.io
```

Важная деталь: `ClusterRole` можно привязать через обычный `RoleBinding` — тогда она будет действовать только в том namespace, где создан `RoleBinding`. Это удобно, когда одинаковый набор правил нужен в нескольких namespace, но не во всём кластере сразу.

Классический промах — создать `Role` в одном namespace и попытаться сослаться на неё из `RoleBinding` в другом. Kubernetes примет такой `RoleBinding` без ошибки, но прав он не даст: `roleRef` разрешается только внутри namespace самой привязки, а существование роли при создании `RoleBinding` не проверяется.

**Правила**
Сама по себе `Role` — это пустая оболочка, пока в ней не прописаны конкретные правила. Именно правила определяют, к каким объектам Kubernetes и каким образом получит доступ субъект.

Каждое правило в поле `rules` состоит из трёх обязательных частей:
- `apiGroups`: К какой группе API относится ресурс
- `resources`: Конкретные типы объектов (Pod, Service и т.д.)
- `verbs`: Допустимые действия над этими объектами

Рассмотрим пример `Role`, которая позволяет читать поды и просматривать их логи:

```
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
  namespace: production
rules:
  - apiGroups: [""]
    resources: ["pods", "pods/log"]
    verbs: ["get", "list", "watch"]
```

apiGroup — это пространство имён внутри Kubernetes API, по которому сгруппированы ресурсы. Пустая строка `""` означает core group — базовую группу, куда входят `pods`, `services`, `configmaps`, `secrets`, `nodes`.

Ресурсы из расширенных групп требуют явного указания:

```
- apiGroups: ["apps"]
  resources: ["deployments", "replicasets"]
  verbs: ["get", "list", "update"]

- apiGroups: ["batch"]
  resources: ["jobs", "cronjobs"]
  verbs: ["create", "delete"]
```

Чтобы узнать группу любого ресурса, используют команду: `kubectl api-resources --namespaced=true`

В выводе колонка `APIVERSION` покажет группу: `apps/v1` означает группу `apps`, `v1` без префикса — core group.

Поле `resources` принимает имена в множественном числе: `pods`, `services`, `deployments`. Kubernetes также поддерживает субресурсы — вложенные эндпоинты конкретного объекта. Они записываются через слеш:

- `pods/log` — логи пода
- `pods/exec` — выполнение команд внутри пода
- `pods/portforward` — проброс портов
- `deployments/scale` — масштабирование деплоймента

Субресурсы нужно разрешать отдельно. Если вы дали доступ к `pods`, это не даёт автоматически доступ к `pods/exec`. Это важная деталь при настройке прав для CI/CD-агентов и операторов.

Звёздочка `*` работает как wildcard и означает «все»:

```
- apiGroups: ["*"]
  resources: ["*"]
  verbs: ["*"]
```

Такое правило даёт полный доступ ко всему — это эквивалент роли администратора пространства имён. В продакшене подобные правила почти всегда избыточны и нарушают принцип минимальных привилегий (least privilege).

Типовая ошибка начинающих — указать неверную группу API. Например, написать `apiGroups: ["apps"]` для `pods` вместо `""`. В этом случае правило просто не сработает, а `kubectl auth can-i` вернёт `no` без явной ошибки. Всегда проверяйте группу через `kubectl api-resources` перед написанием манифеста.

**ServiceAccount**
Когда под обращается к Kubernetes API — например, чтобы получить список других подов или прочитать ConfigMap — кластер должен понять, кто делает этот запрос и какие права у него есть. Для этого существует ServiceAccount: специальный объект Kubernetes, который представляет идентичность рабочей нагрузки внутри кластера.

По умолчанию каждый namespace содержит ServiceAccount с именем `default`. Если при создании пода не указать другой аккаунт, под автоматически получит именно его. Kubernetes монтирует токен этого аккаунта внутрь контейнера по пути:

```
/var/run/secrets/kubernetes.io/serviceaccount/token
```

Этот токен — JWT-токен, который под предъявляет API-серверу при каждом запросе. API-сервер проверяет токен и определяет, какие RBAC-правила применить.

Создать отдельный ServiceAccount просто:

```
apiVersion: v1
kind: ServiceAccount
metadata:
  name: app-reader
  namespace: production
```

Затем его нужно указать в спецификации пода:

```
apiVersion: v1
kind: Pod
metadata:
  name: my-app
  namespace: production
spec:
  serviceAccountName: app-reader
  containers:
    - name: app
      image: my-app:1.0
```

После этого под получит токен аккаунта `app-reader`, и все его обращения к API будут проверяться по правилам, привязанным именно к этому аккаунту через RoleBinding или ClusterRoleBinding.

Не каждому поду нужен доступ к Kubernetes API. Если приложение — простой веб-сервер, которому API не нужен, монтировать токен бессмысленно и небезопасно: при компрометации контейнера атакующий получит готовый токен для работы с кластером.

`automountServiceAccountToken` — флаг, который отключает автоматическое монтирование токена. Его можно задать на уровне ServiceAccount или на уровне пода. Настройка на уровне пода имеет приоритет.

Отключить монтирование для всего ServiceAccount:

```
apiVersion: v1
kind: ServiceAccount
metadata:
  name: no-api-access
  namespace: production
automountServiceAccountToken: false
```

Отключить только для конкретного пода, даже если аккаунт разрешает монтирование:

```
spec:
  serviceAccountName: app-reader
  automountServiceAccountToken: false
  containers:
    - name: app
      image: my-app:1.0
```

Распространённая проблема: разработчик создаёт RoleBinding, привязывает права к ServiceAccount, но под продолжает получать ошибки `403 Forbidden`. Причина — под использует аккаунт `default`, а не тот, к которому привязаны права. Всегда явно указывайте `serviceAccountName` в спецификации пода и проверяйте, что имя совпадает с именем в RoleBinding.

Связка «ServiceAccount + RoleBinding» работает как пропуск: ServiceAccount — это удостоверение, RoleBinding — список разрешений на этом удостоверении. Без явного назначения аккаунта под будет ходить с пропуском `default`, у которого прав минимум.