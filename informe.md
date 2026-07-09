# Práctica servidor web

# 1. Título

Implementación de una arquitectura de microservicios utilizando Docker Compose y FastAPI

# 2. Tiempo de duración

La práctica tuvo una duración aproximada de 120 minutos.

# 3. Fundamentos

La arquitectura de microservicios es un estilo de desarrollo de software que consiste en dividir una aplicación en múltiples servicios pequeños e independientes. Cada servicio se encarga de una responsabilidad específica y puede desarrollarse, desplegarse y mantenerse de forma independiente. Esta arquitectura facilita el mantenimiento, la escalabilidad y la disponibilidad de las aplicaciones modernas.

Docker es una plataforma que permite ejecutar aplicaciones dentro de contenedores, proporcionando un entorno aislado y consistente sin importar el sistema operativo donde se despliegue. Gracias a Docker es posible empaquetar una aplicación junto con todas sus dependencias, evitando problemas de compatibilidad y facilitando la distribución del software.

Para administrar varios contenedores simultáneamente se utiliza Docker Compose, herramienta que permite definir todos los servicios necesarios mediante un archivo `docker-compose.yml`. En este archivo se pueden especificar imágenes, redes, volúmenes, puertos, variables de entorno y dependencias entre servicios.

En esta práctica se tomó como base el proyecto OpenMotor desarrollado con FastAPI. Debido a que no se disponía de un proyecto de titulación ni del proyecto institucional PIENSA, se utilizó este proyecto como caso de estudio para aplicar los conceptos solicitados en la práctica. Se realizó un despliegue independiente de varios servicios utilizando Docker Compose junto con un API Gateway basado en Nginx, permitiendo comprender la organización y comunicación de los contenedores dentro de una misma red Docker.

El API Gateway actúa como un único punto de entrada para las solicitudes realizadas por los clientes, permitiendo centralizar el acceso a los diferentes servicios. Aunque los servicios desplegados corresponden a distintas instancias del mismo proyecto, esta implementación permite comprender el funcionamiento general de una arquitectura basada en microservicios y la importancia del despliegue independiente.

Como complemento se investigó el uso de imágenes Docker con construcción Multi-Stage, técnica que permite reducir significativamente el tamaño de la imagen final al separar la fase de compilación de la fase de ejecución, mejorando el rendimiento y optimizando el proceso de despliegue.

![Figura 1-1. Diagrama de arquitectura](diagramas/diagrama.png)

# 4. Conocimientos previos

Para desarrollar esta práctica fue necesario conocer los siguientes temas:

- Comandos básicos de Linux.
- Manejo de terminal Ubuntu.
- Uso de Git y GitHub.
- Conceptos básicos de Docker.
- Docker Compose.
- Redes y puertos en Docker.
- Conceptos básicos de FastAPI.
- Arquitectura de microservicios.

# 5. Objetivos a alcanzar

- Comprender el funcionamiento de una arquitectura basada en microservicios.
- Desplegar varios servicios utilizando Docker Compose.
- Construir una imagen Docker para una aplicación desarrollada con FastAPI.
- Implementar un API Gateway utilizando Nginx.
- Verificar la comunicación entre servicios mediante una red Docker.
- Investigar la técnica Multi-Stage para optimizar imágenes Docker.

# 6. Equipo necesario

- Computador con Ubuntu Linux.
- Docker Engine.
- Docker Compose.
- Git.
- Conexión a Internet.
- Navegador web.
- Visual Studio Code.

# 7. Material de apoyo

- Documentación oficial de Docker.
- Documentación oficial de Docker Compose.
- Documentación oficial de FastAPI.
- Documentación oficial de Nginx.
- Repositorio OpenMotor.
- Guía de la asignatura.

# 8. Procedimiento

## Paso 1. Configuración del Dockerfile

Se revisó y configuró el archivo Dockerfile encargado de construir la imagen Docker de la aplicación FastAPI.

![Figura 1-2. Dockerfile](img/dockerfile.png)

---

## Paso 2. Configuración del archivo docker-compose.yml

Se definieron los servicios correspondientes al API Gateway y a las instancias de la aplicación, además de la red utilizada para la comunicación entre ellos.

![Figura 1-3. Docker Compose](img/docker-compose.png)

---

## Paso 3. Construcción de la imagen

Se generó la imagen Docker utilizando Docker Compose.

```bash
sudo docker compose build --no-cache
```

![Figura 1-4. Construcción de la imagen](img/docker-build.png)

---

## Paso 4. Levantar los servicios

Se iniciaron todos los contenedores definidos dentro del archivo docker-compose.yml.

```bash
sudo docker compose up -d
```

![Figura 1-5. Servicios iniciados](img/docker-up.png)

---

## Paso 5. Verificación de los contenedores

Se comprobó que todos los servicios estuvieran ejecutándose correctamente mediante el comando docker ps.

```bash
sudo docker ps
```

![Figura 1-6. Contenedores activos](img/docker-ps.png)

---

## Paso 6. Verificación de la red Docker

Se verificó la creación de la red utilizada por los servicios para su comunicación interna.

```bash
sudo docker network ls
```

![Figura 1-7. Redes Docker](img/docker-network.png)

---

## Paso 7. Verificación del servicio de autenticación

Se accedió al servicio disponible en el puerto **8001**, comprobando la documentación automática generada por FastAPI.

![Figura 1-8. Servicio Auth](img/auth-service.png)

---

## Paso 8. Verificación del servicio de clientes

Posteriormente se verificó el servicio disponible en el puerto **8002**. En esta captura se muestra otra sección de la documentación para evidenciar que el servicio se encuentra disponible de manera independiente.

![Figura 1-9. Servicio Clientes](img/clientes-service.png)

---

## Paso 9. Verificación del servicio de vehículos

Finalmente se comprobó el servicio disponible en el puerto **8003**, desplazando la documentación hacia otra sección para visualizar más endpoints publicados por la aplicación.

![Figura 1-10. Servicio Vehículos](img/vehiculos-service.png)

# 9. Resultados esperados

Como resultado de la práctica fue posible desplegar correctamente una arquitectura basada en Docker Compose utilizando una aplicación desarrollada con FastAPI. Se construyó una imagen Docker personalizada, posteriormente utilizada para crear varias instancias independientes de la aplicación junto con un API Gateway basado en Nginx.

Se verificó el correcto funcionamiento de los servicios mediante Docker, comprobando la existencia de los contenedores, la red creada automáticamente y el acceso a cada uno de los endpoints publicados en los diferentes puertos. Además, se investigó el uso de imágenes Multi-Stage como una alternativa para optimizar futuras implementaciones reduciendo el tamaño de las imágenes generadas.

La práctica permitió comprender los principios fundamentales del despliegue de aplicaciones utilizando contenedores y cómo Docker Compose simplifica la administración de múltiples servicios dentro de una misma infraestructura.

# 10. Bibliografía

Docker Inc. (2024). *Docker Documentation*. https://docs.docker.com/

FastAPI. (2024). *FastAPI Documentation*. https://fastapi.tiangolo.com/

NGINX. (2024). *NGINX Documentation*. https://nginx.org/

GitHub. (2026). *OpenMotor*. https://github.com/iRogier/Openmotor

Docker Inc. (2024). *Multi-stage builds*. https://docs.docker.com/build/building/multi-stage/
