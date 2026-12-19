# Petstore monolítico — Trabajo final DevSecOps

Este repositorio contiene la aplicación Java EE 7 Petstore y el `Jenkinsfile`
para la parte **monolítica** de la evaluación. El artefacto que se publica es
`target/applicationPetstore.war`.

## 1. Qué hace el pipeline

El pipeline ejecuta, en este orden:

1. **Build:** compila el código con Maven y Java 17.
2. **Testing:** ejecuta las pruebas JUnit y publica los resultados de Surefire
   en Jenkins.
3. **Coverage:** genera el reporte de cobertura Jacoco (`target/site/jacoco/`).
4. **SonarQube:** envía el análisis y el reporte XML de Jacoco al servidor
   SonarQube configurado en Jenkins.
5. **Quality Gate:** detiene el pipeline si SonarQube rechaza la calidad.
6. **Package:** empaqueta y archiva `target/applicationPetstore.war`.
7. **Publish to Artifactory:** publica el WAR en el repositorio Maven
   `libs-release-local`.

El pipeline está en [`Jenkinsfile`](./Jenkinsfile). No guarda contraseñas ni
tokens en el repositorio.

## 2. Requisitos

- Repositorio GitHub **público** para este proyecto.
- Jenkins sobre una instancia Ubuntu, con Docker instalado y el usuario de
  Jenkins autorizado a utilizar Docker.
- Java 17 para ejecutar las pruebas localmente. Jenkins utiliza la imagen
  `maven:3.9.9-eclipse-temurin-17`.
- SonarQube accesible desde Jenkins.
- JFrog Artifactory accesible desde Jenkins, con un repositorio Maven local
  llamado `libs-release-local`.
- Plugins de Jenkins: Pipeline, Docker Pipeline, SonarQube Scanner, JUnit,
  Coverage, Credentials Binding y Workspace Cleanup.

El entorno AWS se aprovisiona por separado con el proyecto
`terraform-aws-devops-tools` (carpeta hermana en el workspace de trabajo); su
README explica los pasos de AWS. No copies ese proyecto dentro de este
repositorio público.

### Instancia AWS y capacidad

El despliegue de Jenkins y los servicios DevSecOps para estas pruebas se
ejecutó en una EC2 Ubuntu 24.04 `m7i-flex.2xlarge`, con 8 vCPU, 32 GiB de RAM y
un volumen raíz EBS gp3 de 40 GiB. Se eligió por su capacidad generalista y el
equilibrio entre CPU, memoria y almacenamiento: los 8 vCPU permiten ejecutar
los agentes y stages de build y test, mientras que los 32 GiB ofrecen margen
para los procesos Java de Jenkins, SonarQube y Artifactory, además de Docker.

El log de Jenkins/Sonar de esta ejecución reporta 8 procesadores disponibles y
31 552 MB de memoria visible para el sistema, consistente con una instancia de
32 GiB. Es una comprobación de recursos detectados, no un benchmark de
rendimiento: no se midieron throughput, latencia ni carga máxima.

En Ubuntu, toma una referencia rápida antes y durante el pipeline:

```bash
nproc
free -h
df -h /
vmstat 1 5
docker stats --no-stream
sudo journalctl -k --since "1 hour ago" | grep -Ei 'oom|out of memory|killed process'
```

## 3. Configurar Jenkins antes de ejecutar el pipeline

### 3.1 GitHub para el escaneo del repositorio

El repositorio es público y Jenkins puede clonarlo sin credenciales. Para que
el escaneo Multibranch no consuma la cuota anónima de GitHub, crea un
fine-grained token en **GitHub > Settings > Developer settings > Personal
access tokens**:

1. Limita **Repository access** a este repositorio (y al Petclinic si vas a
   reutilizar el token para ambos).
2. En **Repository permissions**, pulsa **Add permissions**, busca **Contents**
   y selecciona **Read-only**. **Metadata: Read-only** es obligatorio y GitHub
   normalmente lo agrega automaticamente; si aparece, dejalo en solo lectura.
   Si Jenkins debe publicar el estado del build en GitHub, agrega tambien
   **Commit statuses: Read and write**. Sin ese permiso el pipeline puede
   ejecutarse, pero Jenkins registra un 403 al actualizar el estado del commit.
   No agregues otros permisos de escritura ni de Actions.
3. Genera el token y cópialo; GitHub no vuelve a mostrarlo.

En Jenkins abre **Manage Jenkins > Credentials > System > Global credentials
(unrestricted) > Add Credentials** y crea:

    Kind: Username with password
    Scope: Global
    Username: tu usuario de GitHub
    Password: fine-grained token
    ID: github-readonly

Al configurar el job, selecciona `github-readonly` en **Branch Sources >
GitHub > Credentials**. Para un repositorio público, el token no es obligatorio
para clonar, pero evita el límite anónimo de API.

### 3.2 SonarQube

1. En SonarQube, abre el menú de usuario > **My Account > Security**, genera un
   token de usuario con permiso para analizar el proyecto y cópialo.
2. En Jenkins, crea una credencial global **Secret text**:

       Secret: token de SonarQube
       ID: sonarqube-token

3. Abre **Manage Jenkins > System > SonarQube installations** y crea/edita:

       Name: sonarqube
       Server URL: http://<IP_PUBLICA>:9000
       Server authentication token: selecciona sonarqube-token

   Guarda. El nombre `sonarqube` debe coincidir exactamente con el
   `withSonarQubeEnv('sonarqube')` del Jenkinsfile.
4. En SonarQube, abre **Administration > Configuration > Webhooks** y crea:

       http://<IP_PUBLICA>:8080/sonarqube-webhook/

   Este webhook permite que el stage Quality Gate notifique el resultado a
   Jenkins. El proyecto utiliza la clave
   `org.agoncal.application:petstoreee7`; el token debe poder analizarlo o
   crearlo.

### 3.3 Artifactory

1. En Artifactory, completa el asistente inicial, cambia la contraseña de
   `admin` y establece el **Set Base URL** como
   `http://<IP_PUBLICA>:8082` (sin `/ui/` ni `/artifactory`).
2. Crea un repositorio **Local > Maven** llamado exactamente
   `libs-release-local`.
3. Crea un usuario local `jenkins-deployer`, sin privilegios de administrador.
   Dale permisos **Read** y **Deploy/Cache** solo en `libs-release-local`.
4. Prepara fuera del repositorio un `settings.xml` con el usuario y la
   contraseña/token de ese usuario:

       <settings>
         <servers>
           <server>
             <id>artifactory</id>
             <username>jenkins-deployer</username>
             <password>CONTRASENA_O_TOKEN</password>
           </server>
         </servers>
       </settings>

5. En Jenkins crea la credencial global **Secret file**:

       File: el settings.xml privado
       ID: artifactory-settings

6. Crea otra credencial global **Secret text**:

       Secret: http://<IP_PUBLICA>:8082/artifactory
       ID: artifactory-url

   No incluyas `/libs-release-local` en la URL: el Jenkinsfile lo agrega.
   Nunca subas el `settings.xml` con secretos a Git.

## 4. Publicar el repositorio y crear el job

Desde una terminal situada en esta carpeta, crea el repositorio público vacío
en GitHub y ejecuta:

```bash
git init
git add .
git commit -m "Preparar pipeline DevSecOps del Petstore"
git branch -M main
git remote add origin https://github.com/<USUARIO>/mitocode-petstore-monolith.git
git push -u origin main
```

En Jenkins, crea un **New Item > Multibranch Pipeline**. En **Branch Sources >
Add source > GitHub**, configura el propietario y el repositorio, selecciona
`github-readonly` en **Credentials** y guarda. En **Build Configuration** usa
`by Jenkinsfile` y deja `Jenkinsfile` como **Script Path**. Ejecuta
**Scan Multibranch Pipeline Now** y luego el branch job `main`.

Verifica que los plugins Pipeline, GitHub Branch Source, SonarQube Scanner,
JUnit, Coverage, Credentials Binding, Docker Pipeline y Workspace Cleanup
estén instalados. El agente debe tener Docker disponible y permisos sobre el
socket de Docker.

## 5. Ejecutar y comprobar

Ejecuta el job en Jenkins y comprueba que todos los stages terminen en verde.
En particular:

- JUnit debe mostrar los reportes de `target/surefire-reports/`.
- Jacoco debe producir `target/site/jacoco/jacoco.xml`.
- SonarQube debe aceptar el análisis y el Quality Gate.
- Jenkins debe archivar `target/applicationPetstore.war`.
- Artifactory debe mostrar el artefacto bajo las coordenadas
  `org.agoncal.application:petstoreee7:<version del pom.xml>`.

Para probar localmente (requiere JDK 17 y Maven instalado):

```bash
mvn clean verify
```

El WAR debe quedar en `target/applicationPetstore.war`.

### Probar con Docker un WAR descargado de Artifactory

Descarga desde `libs-release-local` la versión que quieras probar y, en
PowerShell, cambia a la carpeta donde quedó el archivo. Por ejemplo, si
descargaste `petstoreee7-7.0.2.war`, ejecuta:

```powershell
$war = (Resolve-Path .\petstoreee7-7.0.2.war).Path
docker run --rm -p 8080:8080 --mount "type=bind,source=$war,target=/opt/jboss/wildfly/standalone/deployments/applicationPetstore.war,readonly" quay.io/wildfly/wildfly:26.1.3.Final-jdk17
```

Si descargaste otra versión, reemplaza el nombre del archivo en el comando.
Espera a que WildFly indique que `applicationPetstore.war` se desplegó y prueba:

- Aplicación: `http://localhost:8080/applicationPetstore/`
- Contrato Swagger: `http://localhost:8080/applicationPetstore/swagger.json`

Pulsa `Ctrl+C` para detener y eliminar el contenedor. Si el puerto 8080 está
ocupado, cambia `-p 8080:8080` por `-p 8081:8080` y usa el puerto 8081 en las URL.

### Resultados de las pruebas rápidas

El 19-12-2026, `mvn -B -ntp clean verify -DskipITs=true` pasó con la misma
imagen Maven/Java 17 del pipeline: 9 pruebas, 0 fallos, y generó
`target/applicationPetstore.war`. Además, el WAR `7.0.2` descargado de
Artifactory se desplegó en WildFly `26.1.3.Final-jdk17`; la petición a
`/applicationPetstore/swagger.json` respondió HTTP 200. El POM actual declara
`7.0.3`, por lo que hay que repetir la comprobación con esa versión una vez
publicada. Estas son verificaciones funcionales rápidas, no una prueba de carga
ni una medición de rendimiento de la EC2.

## 6. Entrega de la evaluación

Repite el proceso con el repositorio del microservicio. Cuando ambos repositorios
sean públicos y sus pipelines estén ejecutados, envía las dos URL de GitHub a
`devops@mitocodenetwork.com`.

## 7. Créditos

La aplicación base está basada en el trabajo de Antonio Goncalves,
[agoncal-application-petstore-ee7](https://github.com/agoncal/agoncal-application-petstore-ee7),
publicado bajo la licencia Creative Commons Attribution-ShareAlike 3.0
([CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/)). Este proyecto
conserva esa atribución y debe respetar los términos de dicha licencia.
