# Introducción a contenedores
## Contenedores

Un contenedor es una caja estándar, aislada, autosustentable, efímera e inmutable.

![](https://cdnssinc-prod.softserveinc.com/img/blog/containers-security-virtual-machines.PNG)

## Podman

![](https://podman.io/images/podman.svg)

Podman es un motor de contenedores (container engine) que no requiere un demonio para desarrollar, administrar y correr contenedores de acuerdo a la OCI en un sistema Linux. Los contenedores pueden se ejecutados ya sea como usuario root o no.

## Correr un contenedor

`podman images` muestra las imágenes locales guardadas.

`podman ps` muestra el puerto al cual esté conectado/expuesto la imagen creada.

El comando siguiente genera una imagen de contenedor efímera.

`podman run --rm -ti rhel:latest /bin/bash`

Donde:

* --rm remueve el contenedor cuando no se esté utilizando.
* -ti especifica una terminal interactiva.
* :latest es el tag o etiqueta de la imagen.
* - /bin/bash es la terminal interactiva que se especifica.

Para tener/guardar la persistencia se debe crear un virtual file system:

`podman run --rm -ti -v /home/user23/outside:/root/inside:z rhel:latest `

Donde:

-v es la bandera que especifica el file system virtual y se crean los directorios outside e inside.

Dockerfile: 

> FROM centos:latest \
MAINTAINER Miguel Delgadillo <mdelgadi@redhat.com>  
ENV JAVA_HOME  /usr/lib/jvm/java \
RUN yum -y update && yum -y install unzip tar && \ \
    yum install -y java-1.8.0-openjdk-devel && \ \
    yum clean all 
    
Donde:
    
* && - da la capacidad para poder ejecutar varios comandos en una línea. Esto es una buena práctica porque cada línea 
*   genera una capa al contenedor, entre más capas más pesado el contenedor.

* yum clean all limpia la cache de los repositorios que descarga.


## Crear imagen del contenedor

`podman build --rm=true --no-cache --force-rm --tag myjava:1.0 .`

Donde:

* --rm=true elimina el contenedor si la construcción falla.
* --no-cache no guarda memoria cache.
* --force-rm fuerza la eliminación del contenedor.
* . ejecuta en el directorio actual.

## Correr la imagen creada

El siguiente comando corre la imagen creada y realiza todos los procesos especificados en el Dockerfile.

`podman run --rm -ti myjava:1.0 /bin/bash`

Se crea una imagen nueva a partir de la imagen con tag 1.0.

`podman tag myjava:1.0 myjava:latest`

Se elimina la imagen creada con tag _latest_ a partir de la imagen con tag 1.0.

`podman rmi myjava:latest`

## Exponer la imagen creada 

Para poder observar el contenedor desde fuera del mismo contenedor es necesario vincularlo a un puerto por el
cual esté escuchando el mismo.

Para ello, se debe especificar los puertos por dos lados: desde el Dockerfile (el puerto desde el contenedor) y desde la máquina física o virtual.

`podman run --rm -d -p 8055:8023 mywildfly:latest`

Donde:

* -p <puertoLocal>:<puertoConenedor> 
* -mywildfly:lates es la imagen del contenedor.

## Guardar una imagen en un registro público

Existen varios registros públicos, de entre los cuales destacan: Docker Hub, Quay, OpenShift, GCR, Artifactory, entre otros. La idea es poder tener las definiciones de imágenes que se creen en un registro controlado y seguro.

Para subir una imagen a un registro se utiliza el comando `push`. Podman permite subir cualquier imagen a cualquier registro validado por la OCI. 

Los pasos para subir una imagen:

1. Crear una cuenta en cualquier registro público. (Ejemplo: Quay.io de Red Hat). 
2. Crear un repositorio. El path del repositorio tiene el siguiente formato /username/reponame:tag.
3. Autenticar las credenciales para que podman tenga acceso al registro: `podman login quay.io`
4. Subir la imagen al repositorio: `podman push <imagename> quay.io/namespace/repository:tag `

Si se omite la etiqueta `:tag` se guardará por defecto como `latest`.

## Skopeo para mover imágenes entre registros, locales, OCI-layout directories

`skopeo` es una utilidad de línea de comandos que realiza varias operaciones en imágenes de contenedor y repositorios de imágenes.

`skopeo` puede trabajar con imágenes OCI, así como con las imágenes originales de Docker v2.

Skopeo trabaja con registros API V2 como los registros Docker, el registro Atomic, los registros privados, los directorios locales y los directorios locales de diseño OCI. Skopeo no requiere que se ejecute un demonio para realizar estas operaciones que consisten en:

* Copiar una imagen desde y hacia varios mecanismos de almacenamiento. Por ejemplo, puede copiar imágenes de un registro a otro, sin requerir privilegios.
* Inspeccionar una imagen remota que muestre sus propiedades, incluidas sus capas, sin requerir que extraiga la imagen al host.
* Eliminar una imagen de un repositorio de imágenes.
* Cuando lo requiera el repositorio, skopeo puede pasar las credenciales y certificados apropiados para la autenticación.

Los pasos para mover una imagen entre dos registros:
1. Tener dos cuentas en dos registros diferentes con un repositorio creado (Ejemplo Quay y Docker Hub).
2. Autenticar las credenciales en los registros utilizando podman: `podman login <quay.io/docker.io>`
3. Copiar la imagen de un registro a otro: `skopeo copy docker://quay.io/namespace/repository:tag docker://docker.io/namespace/repository:tag`
4. Verificar movimiento en el registro destinatario. 

***

# Kubernetes y Openshift
## PODs

El pod es la abstracción de un contenedor. Lo que significa que no importa la tecnología de contenedores que se utilice un pods se maneja de la misma manera sin saber qué motor de contenedores utiliza (docker, crio, etc.).

## Openshift
Infra

* Registry
* Router

Monitoring

* Prometeus
* Grafana

Logging (Efk)