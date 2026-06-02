# Actividad: Implementación, despliegue y validación de una aplicación en Amazon EKS

**Sigla/Asignatura:** ISY1101 – Introducción a Herramientas DevOps  
**Semana:** 17  
**Experiencia de Aprendizaje:** EA 3  
**Tiempo:** 6 hrs  
**Modalidad de Trabajo:** Presencial  
**Indicadores de Logro:** IL 3.2  
**RA3:** Configura la orquestación de contenedores, utilizando herramientas pertinentes para optimizar el uso de recursos en la nube.

**Objetivo:** Los estudiantes serán capaces de crear un clúster EKS en AWS, configurar nodos y permisos, desplegar aplicaciones desde imágenes en ECR, habilitar balanceo de carga y aplicar políticas básicas de autoescalado y tolerancia a fallos.

---

## Flujo General
1. **Crear clúster EKS**: Seleccionar VPC y subredes (públicas para ALB, privadas para nodos). AWS administra el Control Plane.
2. **Crear Node Group**: EC2 administrados por autoscaling. Se asignan roles IAM.
3. **Conectar kubectl**: Ejecutar `aws configure` y luego generar el `kubeconfig`.
4. **Actualizar imagen en ECR**: Login, Build, tag, y push de la versión `eks-v1`.
5. **Desplegar aplicación**: Deployments + Services en Kubernetes y probar con Load Balancer.
6. **Escalado y Monitoreo**: Validar HPA, tolerancia a fallas y métricas en CloudWatch.

---

## Actividad 1: Crear Cluster EKS

**PASO 0 – Preparar el entorno**
- Entrar a AWS (AWS Academy → abrir consola).
- Verificar región en la esquina superior derecha: Dejar: N. Virginia (us-east-1).
- Tener instalado en tu PC: AWS CLI, Kubectl, Docker Desktop.
- Configurar entorno en tu PC con `aws configure`:
  - Ir a la consola AWS Academy (vocareum) → AWS Details → AWS Cli (show) y copiar valores.
  - Ejecutar `aws configure` e ingresar Key ID, Secret Access Key, región `us-east-1` y formato `none`.
  - Ejecutar `aws configure set aws_session_token "TU_aws_session_token"`
  - Comprobar: `aws sts get-caller-identity`

**PASO 1 – Validar ROL para clúster EKS en IAM**
- Ir a IAM → Roles → Buscar 2 roles (`LabEKSClusterRole` y `LabEKSNodeRole`). Validarlos.

**PASO 2 – Crear el clúster EKS (control plane)**
- Ir a EKS → Clusters → Add cluster → Create.
- Seleccionar "Configuración personalizada".
- **Nombre:** `nombre-eks`
- **Versión:** 1.34 (o recomendada)
- **Roles:** `LabEksClusterRole` para clúster y `LabEksNodeRole` para nodos.
- **Networking:** VPC (creada en act 1.3.1), todas las subnets, y un SG que permita todo.
- **Acceso:** Público y Privado.
- **Métricas:** Cloudwatch.
- **Logs del plano de control:** Habilitar api, audit, authenticator, controllerManager, scheduler.
- **Complementos:** CNI de Amazon VPC, Observabilidad de CloudWatch, Servidor de métricas.
- Clic en crear y esperar ~10-15 min (Estado Active).

**PASO 3 – Crear Node Group (nodos worker)**
- Dentro del clúster EKS → pestaña Compute → Add node group.
- **Nombre:** `nombre-node-eks`
- **Rol IAM:** `LabEksNodeRole`.
- **Tipo capacidad:** SPOT.
- **Instancias:** T3.LARGE.
- **Escalado:** Deseado 1, Mínimo 1, Máximo 3.
- **Subnets:** Todas.

**PASO 4: Después de crear el cluster**
- Ve a VPC → Subnets.
- En las 2 subredes públicas de tu proyecto, agrega las etiquetas:
  - `kubernetes.io/cluster/nombre-eks` = `shared`
  - `kubernetes.io/role/elb` = `1`

**PASO 5 – Conectar kubectl al clúster**
- En tu terminal: `aws eks update-kubeconfig --region us-east-1 --name nombre-tu-eks`
- Verificar: `kubectl get nodes`

**PASO 6 – Validar Metrics Server para HPA**
- `kubectl get pods -n kube-system | grep metrics`
- Probar: `kubectl top nodes` y `kubectl top pods -A`

**PASO 7 - Ver métricas y logs en CloudWatch**
- Ir a CloudWatch → Logs → Log groups.

---

## Actividad 2: Actualizar imágenes en ECR para EKS

**Paso 1: Login en ECR**
```bash
aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin ACCOUNT_ID.dkr.ecr.us-east-1.amazonaws.com
```

**Paso 2: Actualizar imagen FRONTEND**
```bash
cd frontend
docker build -t tienda-frontend .
docker tag tienda-frontend:latest ACCOUNT_ID.dkr.ecr.us-east-1.amazonaws.com/tienda-frontend:eks-v1
docker push ACCOUNT_ID.dkr.ecr.us-east-1.amazonaws.com/tienda-frontend:eks-v1
```

**Paso 3: Actualizar imagen BACKEND**
```bash
cd backend
docker build -t tienda-backend .
docker tag tienda-backend:latest ACCOUNT_ID.dkr.ecr.us-east-1.amazonaws.com/tienda-backend:eks-v1
docker push ACCOUNT_ID.dkr.ecr.us-east-1.amazonaws.com/tienda-backend:eks-v1
```

**Paso 4: Actualizar imagen DB**
```bash
cd db
docker build -t tienda-db .
docker tag tienda-db:latest ACCOUNT_ID.dkr.ecr.us-east-1.amazonaws.com/tienda-db:eks-v1
docker push ACCOUNT_ID.dkr.ecr.us-east-1.amazonaws.com/tienda-db:eks-v1
```

---

## Actividad 3: Despliegue del proyecto en EKS

**PASO 1: Actualizar los YAML**
En la carpeta `/k8s`, actualizar las imágenes a la nueva ruta en `backend-deployment.yaml`, `frontend-deployment.yaml` y `mysql-deployment.yaml`.
Reemplazar `542768639545.dkr.ecr...` por `TU_ACCOUNT_ID.dkr.ecr...` y usar el tag `:eks-v1`.

**PASO 2: Despliegue inicial**
Conectar al cluster con update-kubeconfig.

**PASO 3: Crear namespace de la app**
```bash
cd k8s
kubectl apply -f namespace.yaml
```

**PASO 4: Desplegar Base de Datos (MySQL)**
```bash
kubectl apply -f mysql-secret.yaml
kubectl apply -f mysql-deployment.yaml
kubectl apply -f mysql-service.yaml
```

**PASO 5: Desplegar BACKEND**
```bash
kubectl apply -f backend-deployment.yaml
kubectl apply -f backend-service.yaml
```

**PASO 6: Desplegar FRONTEND (LoadBalancer)**
```bash
kubectl apply -f frontend-deployment.yaml
kubectl apply -f frontend-service.yaml
kubectl get svc tienda-frontend -n tienda
```
*(Copiar IP externa al navegador)*

---

## Actividad 4: Validar escalamiento y monitoreo EKS

**PASO 1 y 2: Desplegar HPA y validar**
```bash
kubectl apply -f backend-hpa.yaml
kubectl apply -f frontend-hpa.yaml
kubectl get hpa -n tienda
```

**PASO 3 y 4: Generar carga y ver escalado**
- Entrar al pod del backend: `kubectl exec -it <nombre-pod> -n tienda -- sh`
- Loop: `while true; do curl -s http://localhost:3001/api/productos > /dev/null; done`
- Monitorear en otra terminal: `kubectl get hpa -n tienda -w`

**PASO 5, 6 y 7: Tolerancia a fallas**
- Eliminar un pod: `kubectl delete pod <pod-name> -n tienda`
- O hacer un kill interno: `kill 1` desde dentro del contenedor.
- Validar auto-healing y livenessProbe.

**PASO 8 y 9: Métricas y CloudWatch**
- Ver métricas con `kubectl top`
- Revisar logs de control plane en la consola de AWS.

---

## Evidencia Requerida (Entregable PPT)
1. Captura del clúster EKS activo y Node Group.
2. Evidencia de `kubectl get nodes / pods`.
3. Capturas de repositorios ECR con imágenes versionadas.
4. Evidencia del despliegue YAML aplicado.
5. Captura del frontend funcionando vía LoadBalancer.
6. Evidencia de HPA (antes y después del escalamiento).
7. Capturas de auto-healing.
8. Evidencia de métricas y logs en CloudWatch.
9. Breve explicación del flujo.
