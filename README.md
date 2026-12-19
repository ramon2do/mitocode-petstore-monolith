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

## 3. Configurar Jenkins antes de ejecutar el pipeline

### 3.1 SonarQube

1. En Jenkins, abre **Manage Jenkins > System**.
2. En **SonarQube servers**, registra el servidor con el nombre exacto
   `sonarqube`.
3. Crea un token en SonarQube y guárdalo como credencial **Secret text**.
4. Selecciona esa credencial para el servidor SonarQube en Jenkins y guarda los
   cambios.
5. Asegúrate de que la URL de SonarQube sea alcanzable desde la instancia
   Jenkins (por ejemplo, `http://<IP_PUBLICA>:9000`).

El proyecto utiliza la clave
`org.agoncal.application:petstoreee7`. El usuario/token de análisis debe tener
permiso para analizar ese proyecto o crearlo en SonarQube.

### 3.2 Artifactory

1. Inicia Artifactory y completa su configuración inicial. Cambia las
   credenciales iniciales y confirma que el servicio escucha en el puerto
   `8082`.
2. En Artifactory, crea o confirma un repositorio Maven local llamado
   `libs-release-local`.
3. En Jenkins, crea una credencial de tipo **Secret file** con el ID exacto
   `artifactory-settings`. El archivo debe ser un `settings.xml` de Maven e
   incluir un servidor con ID `artifactory`, usuario y contraseña:

   ```xml
   <settings>
     <servers>
       <server>
         <id>artifactory</id>
         <username>USUARIO_ARTIFACTORY</username>
         <password>TOKEN_O_CONTRASENA</password>
       </server>
     </servers>
   </settings>
   ```

   Sustituye los marcadores por credenciales reales; guarda el archivo solo en
   Jenkins, nunca en Git.
4. Crea otra credencial de tipo **Secret text**, ID `artifactory-url`, cuyo
   valor sea la URL base, por ejemplo
   `http://<IP_PUBLICA>:8082/artifactory`. No agregues el nombre del repositorio
   al final: el pipeline añade `/libs-release-local`.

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

En Jenkins, crea un job **Multibranch Pipeline** (recomendado) o un Pipeline
asociado a ese repositorio y configura la integración con GitHub. Jenkins debe
leer el `Jenkinsfile` de la raíz. Verifica que el agente tenga Docker disponible
y permisos sobre el socket de Docker.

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
