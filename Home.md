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
    stage("Sonar Analysis") {
        environment{
            scannerHome= tool "SonarQubeScanner"
        }
        steps{
            echo "Sonar analysis started"
            withSonarQubeEnv("Maftei"){
                sh "${scannerHome}/bin/sonar-scanner"
            }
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
    // stage ('Deployto k8S cluster') {
    //   steps{
    //       kubernetesDeploy(
    //           configs: 'javaexpress2.yaml',
    //           kubeconfigId: 'KUBERENETES_CLUSTER_CONFIG',
    //           enableConfigSubstitution: true)
    //   }
    // }
    // stage('Deploy to k8s cluster'){
    //     steps{
    //         sh 'kubectl apply -f javaexpress2.yaml'
    //     }
    // }
 }

}


This is the yaml file to deploy the app in k8s

![yamlFileforK8s](https://user-images.githubusercontent.com/16056355/155832731-5fabdc45-179c-4626-9076-9d4346cbac7e.PNG)


![jenkinspipiline]![jenkinspipeline](https://user-images.githubusercontent.com/16056355/183694156-2e6579e0-590d-4d82-a495-b6227731d2af.PNG)

Here is the app from k8s and the test from Postman:
![PostmanJavaexpress](https://user-images.githubusercontent.com/16056355/155855238-9cef92ab-daa3-44b8-81ac-719bb433f1ba.PNG)
![k8sjavaexpressTest](https://user-images.githubusercontent.com/16056355/155855241-e21f7394-a968-419f-a0d9-cf28c929f27a.PNG)
![image](https://user-images.githubusercontent.com/16056355/159158334-ab604ff8-e940-48c3-bd30-98a0337f67a3.png)

