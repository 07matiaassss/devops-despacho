# DevOps Backend Despachos - Innovatech Chile

## Descripción

Este repositorio contiene el microservicio Backend de Despachos del proyecto Innovatech Chile.

El servicio fue desarrollado con Spring Boot y Java 17. Está contenedorizado mediante Docker, se ejecuta en una instancia EC2 privada de AWS y utiliza una base de datos MySQL en contenedor con persistencia mediante volúmenes Docker.

## Tecnologías utilizadas

- Java 17
- Spring Boot
- Maven
- Spring Data JPA
- MySQL
- Docker
- Docker Compose
- GitHub Actions
- Docker Hub
- AWS EC2

## Arquitectura del servicio (actualizada — EFT, migración de EC2 a EKS)

A partir de la EFT el proyecto se orquesta con **Amazon EKS**. El
microservicio de despachos corre en pods dentro de un Deployment, con su
propia base de datos MySQL como StatefulSet en el namespace `innovatech`.

```text
Internet
   |
   v
Network Load Balancer (Service type=LoadBalancer)
   |
   v
Deployment back-despachos (2-6 réplicas, HPA por CPU/memoria)
   |
   v
Service ClusterIP mysql-despachos -> StatefulSet mysql-despachos (emptyDir efimero)
```

Los nodos (t3.small, min 2 / max 4) viven en subredes privadas de la VPC;
solo el Network Load Balancer queda expuesto a Internet. Definición del
cluster en `infra/README.md` (carpeta compartida del proyecto),
manifiestos de este servicio en `k8s/`.

### Configuración del cluster y autoscaling (HPA)

- **Nodos**: 2 nodos t3.small base, ASG hasta 4.
- **Autoscaling de la app**: `HorizontalPodAutoscaler` (`k8s/21-back-despachos.yaml`),
  mínimo 2 / máximo 6 réplicas, target 60% CPU y 75% memoria. El HPA
  reacciona en segundos a picos de tráfico; el escalado de nodos (más lento)
  solo entra si ya no caben más pods.
- **Balanceo de carga**: Service `back-despachos` tipo `LoadBalancer` (NLB),
  reparte tráfico entre todas las réplicas activas.
- **Logs y métricas**: `kubectl logs -n innovatech deployment/back-despachos`
  o CloudWatch Logs (control plane); CPU/memoria vía `kubectl top pods -n innovatech`
  (metrics-server) — la misma fuente que usa el HPA. Se intento ademas habilitar
  CloudWatch Container Insights para metricas de contenedores, pero quedo
  bloqueado por una restriccion de IAM/SCP propia del AWS Academy Learner Lab
  (detalle en la seccion 8.4 del informe).
