Welcome to the javaexpress wiki!

This project is a simple spring-boot application which has behind a Jenkins server, docker server, and k8s server.

Below you can find my jenkins pipeline which is in  progress, I have build the image and publish it to docker hub(up to here is doing the build automatcly with maven and I am using Poll SCM(cron job) for automatically trigger the master branch), and I have made manually the yaml file for k8s.
I am using for this project VMs with centos7.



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
    stage ('Deployto k8S cluster'  using kuberentes plugin from jenkins) {
          steps{
              kubernetesDeploy(
              configs: 'javaexpress2.yaml',
              kubeconfigId: 'KUBERENETES_CLUSTER_CONFIG',
              enableConfigSubstitution: true)
      }
    }
       using kubectl CLI from jenkins server
    stage('Deploy to k8s cluster'){
        steps{
            sh 'kubectl apply -f javaexpress2.yaml'
        }
    }
}

}

This is the yaml file to deploy the app in k8s

![yamlFileforK8s](https://user-images.githubusercontent.com/16056355/155832731-5fabdc45-179c-4626-9076-9d4346cbac7e.PNG)


![jenkinspipiline]![jenkinspipeline](https://user-images.githubusercontent.com/16056355/183694156-2e6579e0-590d-4d82-a495-b6227731d2af.PNG)

Here is the app from k8s and the test from Postman:
![PostmanJavaexpress](https://user-images.githubusercontent.com/16056355/155855238-9cef92ab-daa3-44b8-81ac-719bb433f1ba.PNG)
![k8sjavaexpressTest](https://user-images.githubusercontent.com/16056355/155855241-e21f7394-a968-419f-a0d9-cf28c929f27a.PNG)
![image](https://user-images.githubusercontent.com/16056355/159158334-ab604ff8-e940-48c3-bd30-98a0337f67a3.png)


