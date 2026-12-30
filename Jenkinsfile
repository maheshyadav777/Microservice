pipeline {
    agent any

    stages {
        stage('Deploy To Kubernetes cluster') {
            steps {
             withKubeCredentials(kubectlCredentials: [[
    credentialsId: 
    serverUrl: 
    namespace: 'webapps'
]]) {
                    sh "kubectl apply -f deployment-service.yml"
                    sleep 60
                    
                }
            }
        }
        
        stage('verify Deployment') {
            steps {
                withKubeCredentials(kubectlCredentials: [[caCertificate: '', clusterName: 'EKS-1', contextName: '', namespace: 'webapps', serverUrl: ]]) {
                    sh "kubectl get svc -n webapps"
                }
            }
        }
    }
}
