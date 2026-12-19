pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
    }

    environment {
        MAVEN_OPTS = '-Dmaven.repo.local=.m2/repository'
        SONAR_USER_HOME = "${WORKSPACE}/.sonar"
        ARTIFACTORY_REPOSITORY = 'libs-release-local'
    }

    stages {
        stage('Build') {
            agent {
                docker {
                    image 'maven:3.9.9-eclipse-temurin-17'
                    reuseNode true
                }
            }
            steps {
                sh 'mvn -B -ntp clean compile'
            }
        }

        stage('Testing') {
            agent {
                docker {
                    image 'maven:3.9.9-eclipse-temurin-17'
                    reuseNode true
                }
            }
            steps {
                sh 'mvn -B -ntp test'
            }
            post {
                always {
                    junit 'target/surefire-reports/*.xml'
                }
            }
        }

        stage('Coverage') {
            agent {
                docker {
                    image 'maven:3.9.9-eclipse-temurin-17'
                    reuseNode true
                }
            }
            steps {
                sh 'mvn -B -ntp jacoco:report'
            }
            post {
                success {
                    archiveArtifacts artifacts: 'target/site/jacoco/**', fingerprint: true
                }
            }
        }

        stage('SonarQube') {
            agent {
                docker {
                    image 'maven:3.9.9-eclipse-temurin-17'
                    reuseNode true
                }
            }
            steps {
                withSonarQubeEnv('sonarqube') {
                    sh '''
                        mvn -B -ntp org.sonarsource.scanner.maven:sonar-maven-plugin:sonar \
                          -Dsonar.projectKey=org.agoncal.application:petstoreee7 \
                          -Dsonar.coverage.jacoco.xmlReportPaths=target/site/jacoco/jacoco.xml
                    '''
                }
            }
        }

        stage('Quality Gate') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        stage('Package') {
            agent {
                docker {
                    image 'maven:3.9.9-eclipse-temurin-17'
                    reuseNode true
                }
            }
            steps {
                sh 'mvn -B -ntp package -DskipTests'
                script {
                    def pom = readMavenPom file: 'pom.xml'
                    env.POM_GROUP_ID = pom.groupId
                    env.POM_ARTIFACT_ID = pom.artifactId
                    env.POM_VERSION = pom.version
                    env.POM_PACKAGING = pom.packaging
                    env.POM_ARTIFACT_FILE = "target/${pom.build.finalName}.${pom.packaging}"
                }
                archiveArtifacts artifacts: env.POM_ARTIFACT_FILE, fingerprint: true
            }
        }

        stage('Publish to Artifactory') {
            agent {
                docker {
                    image 'maven:3.9.9-eclipse-temurin-17'
                    reuseNode true
                }
            }
            environment {
                ARTIFACTORY_URL = credentials('artifactory-url')
            }
            steps {
                withCredentials([file(credentialsId: 'artifactory-settings', variable: 'MAVEN_SETTINGS')]) {
                    sh '''
                        mvn -B -ntp \
                          org.apache.maven.plugins:maven-deploy-plugin:3.1.4:deploy-file \
                          -s "$MAVEN_SETTINGS" \
                          -Dfile="$POM_ARTIFACT_FILE" \
                          -DgroupId="$POM_GROUP_ID" \
                          -DartifactId="$POM_ARTIFACT_ID" \
                          -Dversion="$POM_VERSION" \
                          -Dpackaging="$POM_PACKAGING" \
                          -DgeneratePom=true \
                          -DrepositoryId=artifactory \
                          -Durl="$ARTIFACTORY_URL/$ARTIFACTORY_REPOSITORY"
                    '''
                }
            }
        }
    }

    post {
        cleanup {
            cleanWs()
        }
    }
}
