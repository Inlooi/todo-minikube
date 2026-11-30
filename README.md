# Цель работы
Продолжить работу с ToDo-backend в minikube: вынести настройки в ConfigMap и Secret, добавить проверки работоспособности, увеличить число реплик и обновить приложение без простоя с последующим откатом.
<br><br>


# Step 0: Подготовка
Вывод kubectl get deployment,service todo-backend, kubectl get pods и ответ curl с кодом 200.
<br><br>
<img width="752" height="160" alt="10" src="https://github.com/user-attachments/assets/7d31eaad-1387-4e60-ab02-6d500627000a" />
<br><br>
<img width="765" height="221" alt="9" src="https://github.com/user-attachments/assets/5faedf0d-69f2-4054-a8a9-58d01279d260" />


# Step 1: ConfigMap
Создайте файл k8s/configmap.yaml с обычными настройками приложения [1]:
```bash
apiVersion: v1
kind: ConfigMap
metadata:
  name: todo-config
data:
  DB_HOST: "postgres"
  DB_PORT: "5432"
  DB_NAME: "todo"
  LOG_LEVEL: "info"
```

# Step 2: Secret
Вывод kubectl describe configmap todo-config и раскодированный пароль (пароль замазан).
<br><br>
<img width="790" height="410" alt="11" src="https://github.com/user-attachments/assets/9d7cd26e-b537-4332-bfed-65c82f60d8cb" />
<br><br>
<img width="957" height="66" alt="12" src="https://github.com/user-attachments/assets/ede4f6f7-d21d-4bd0-aa34-e467de666e18" />

# Step 3: Подключить ConfigMap и Secret к Deployment
Вывод env до и после rollout restart: видно, что LOG_LEVEL изменился только после перезапуска.
<br><br>
<img width="875" height="99" alt="14" src="https://github.com/user-attachments/assets/0d7cd341-7466-4561-b036-c3fa6665fcc4" />
<br><br>
<img width="939" height="125" alt="13" src="https://github.com/user-attachments/assets/956fdcb6-305c-41d7-aaec-772020f535f6" />

# Step 4: Liveness и readiness probes
kubectl get pods с новым Pod'ом в состоянии 0/1 и строка Readiness probe failed из kubectl describe pod.
<br><br>
<img width="942" height="107" alt="15" src="https://github.com/user-attachments/assets/5d45df11-e175-402d-aff3-a1f9c6efe139" />
<br><br>
<img width="945" height="136" alt="16" src="https://github.com/user-attachments/assets/2cac31c1-f723-4927-8d7b-787471fe8cd5" />

# Step 5: Масштабирование
Три Pod'а в состоянии Running 1/1 и три адреса в EndpointSlice.
<br><br>
<img width="948" height="152" alt="17" src="https://github.com/user-attachments/assets/fa141f13-1eb7-4e22-bdce-e9461b5c37e9" />

# Step 6: Rolling update и откат
Вывод kubectl rollout history, Pod в состоянии ImagePullBackOff рядом с тремя работающими и результат rollout undo.
<br><br>
<img width="959" height="188" alt="18" src="https://github.com/user-attachments/assets/70a86530-616b-4c1a-88ba-532b7857fae7" />
<br><br>
<img width="956" height="218" alt="19" src="https://github.com/user-attachments/assets/5cdc0d26-63e1-4be4-bffd-bbe793f3a2bc" />

# Бонус. Автомасштабирование (HPA)
Вывод kubectl get hpa --watch, где видно рост числа реплик (бонус).
<br><br>
<img width="855" height="81" alt="20" src="https://github.com/user-attachments/assets/fb247f30-ee42-44d8-9f9f-da5336990dd4" />
