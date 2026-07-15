🛠️ Kubernetes Troubleshooting Lab: Namespaces, Pods \& Services



This repository demonstrates hands-on troubleshooting of Kubernetes infrastructure, specifically addressing container crashes (OOMKilled), image pull failures, and network service binding issues (Endpoints: <none>).



هذا المستودع يمثل تطبيقاً عملياً لمحاكاة تشخيص وأتمتة أعطال كوبرنيتيس الشائعة في بيئات الإنتاج، مثل تعطل الحاويات بسبب نقص الذاكرة، وفشل سحب الصور، ومشاكل ربط شبكات الخدمات بالكبسولات.



🏗️ Architecture \& Flow (بنية الشبكة والتدفق)



The diagram below shows how the Service routes external traffic to the Pod via specific labels, and how resource limits protect the cluster:



🔍 Scenarios Addressed (الأعطال التي تم حلها)



1\. Pod CrashLoopBackOff (OOMKilled \& Wrong Image)



The Issue: The web application pod failed to run, entering a crash loop.



Diagnosis:



Ran kubectl describe pod my-web-pod to check the events.



Discovered an incorrect image tag (nginx:v2.5-wrong) and an Out of Memory termination (OOMKilled).



Resolution: \* Updated the image to a stable version.



Increased the memory limits from 128Mi to 256Mi within the YAML configuration to prevent kernel termination.



2\. Service Endpoints are Empty (Endpoints: <none>)



The Issue: Internal/external traffic could not reach the web server despite the Service being active.



Diagnosis:



Inspected the service using kubectl describe svc my-web-service.



The Endpoints field was <none>, indicating the Service could not detect the running Pod.



Resolution:



Fixed the mismatch between the Service's selector and the Pod's labels.



Successfully routed traffic from NodePort 32365 to Pod container port 80.



💻 Technical Implementation (الملفات التقنية)



📦 1. The Pod Configuration (pod.yaml)



apiVersion: v1

kind: Pod

metadata:

&#x20; name: my-web-pod

&#x20; namespace: dev-space

&#x20; labels:

&#x20;   app: web-app  # The target label for the service

spec:

&#x20; containers:

&#x20; - name: nginx-container

&#x20;   image: nginx:latest

&#x20;   ports:

&#x20;   - containerPort: 80

&#x20;   resources:

&#x20;     requests:

&#x20;       memory: "64Mi"

&#x20;       cpu: "250m"

&#x20;     limits:

&#x20;       memory: "256Mi"  # Increased to prevent OOMKilled

&#x20;       cpu: "500m"





🌐 2. The Service Configuration (service.yaml)



apiVersion: v1

kind: Service

metadata:

&#x20; name: my-web-service

&#x20; namespace: dev-space

spec:

&#x20; type: NodePort

&#x20; selector:

&#x20;   app: web-app  # Must match the Pod's label precisely

&#x20; ports:

&#x20; - port: 80

&#x20;   targetPort: 80

&#x20;   nodePort: 32365  # The external port we exposed in the lab





🚀 Key Takeaways \& Commands (أهم الأوامر والدروس المستفادة)



To reproduce this environment or troubleshoot similar issues, use these core commands:



View Logs: kubectl logs my-web-pod -n dev-space



Check Status \& Events: kubectl describe pod my-web-pod -n dev-space



Edit Live Resources: kubectl edit svc my-web-service -n dev-space



Check Network Routing: kubectl get ep -n dev-space (to ensure endpoints are updated).


---

## 💾 Lab 2: Kubernetes Storage Persistence (تخزين واستمرارية البيانات)

This part of the lab demonstrates how Kubernetes decouples storage from the application lifecycle, ensuring data is not lost when Pods crash or are deleted.

هذا الجزء من المختبر يوضح كيفية فصل التخزين عن دورة حياة التطبيق، وضمان عدم ضياع البيانات عند تعطل الكبسولات أو حذفها.

### ⚙️ How it Works (طريقة العمل الفنية)
1. Created a **PersistentVolumeClaim (PVC)** requesting `1Gi` of storage.
2. Mounted the storage to a **Pod** at the directory `/usr/share/nginx/html`.
3. Tested writing data inside the Pod, deleted the Pod, recreated it, and verified that the data persisted.

### 💻 Storage Yaml Files (ملفات التخزين)
* `pvc.yaml`: Defines the storage size and access modes.
* `pod-with-storage.yaml`: Deploys the application and mounts the PVC volume.

