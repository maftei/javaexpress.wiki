Welcome to the javaexpress wiki!

This project is a simple spring-boot application which has behind a Jenkins server, docker server, and k8s server.

Below you can find my jenkins pipeline which is in  progress, I have build the image an publish it to docker hub(up to here is doing the build automatcly with maven and I am using Poll SCM(cron job) for automatically trigger the master branch), and made manually the yaml file for k8s. I am working to do it automatically.

Also I am using VMs with centos7.



pipeline {

    agent any
    environment{

        PATH = "/opt/maven/bin:$PATH"
    }

    stages{

      stage("Git Clone"){
        steps{
            git credentialsId: 'GIT_HUB_CREDENTIALS', url: 'https://github.com/maftei/javaexpress.git'
        }
    }
    
    stage("Maven Build"){
        steps{
            sh "mvn clean install"
        }
    }
    stage("Create Docker Image"){
        steps{
            
        sh 'docker version'
        sh 'docker build -t springjavaexpress-docker-demo .'
        sh 'docker image list'
        sh 'docker tag springjavaexpress-docker-demo andrei4455/springjavaexpress-docker-demo:springjavaexpress-docker-demo'
        }
    }
    stage("Docker Login"){
        steps{
            withCredentials([string(credentialsId: 'DOCKER_HUB_PASSWORD', variable: 'PASSWORD')]) {
                sh 'docker login -u andrei4455 -p $PASSWORD'
            }
        }
    } 
    
    stage("Push Image to Docker Hub"){
        steps{
            sh 'docker push  andrei4455/springjavaexpress-docker-demo:springjavaexpress-docker-demo'
        }
    }
    
}

}


{
This is the yaml file of k8s to deplloy the app:

apiVersion: apps/v1
kind: Deployment
metadata:
  name: javaexpress-deployment
  labels:
    app: javaexpress
spec:
  replicas: 2
  selector:
    matchLabels:
      app: javaexpress
  template:
    metadata:
      labels:
        app: javaexpress
    spec:
      containers:
      - name: javaexpress
        image: andrei4455/springjavaexpress-docker-demo:springjavaexpress-docker-demo
        imagePullPolicy: Always
        ports:
        - containerPort: 8080
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 1

---
apiVersion: v1
kind: Service
metadata:
  name: javaexpress-service
spec:
  type: NodePort
  selector:
    app: javaexpress
  ports:
    - protocol: TCP
      port: 8080
      targetPort: 8080
      nodePort: 32250}


![jenkinspipiline](https://user-images.githubusercontent.com/16056355/154835087-4be02fb7-c480-4217-ad30-6067117f0905.PNG)

