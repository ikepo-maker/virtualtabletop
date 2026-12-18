pipeline {
    agent { label 'vm-ubuntu' }

    triggers {
        pollSCM('* * * * *')
    }

    options {
        skipDefaultCheckout()
    }

    environment {
        IMAGEN = "vtt:${BUILD_NUMBER}"
    }

    stages {
        stage('Descargar código') {
            steps {
                checkout scm
                sh 'echo "Commit desplegado: $(git rev-parse --short HEAD)"'
            }
        }
        stage('Preparar minikube') {
            steps {
                sh 'minikube status > /dev/null 2>&1 || minikube start --driver=docker'
            }
        }
        stage('Construir imagen') {
            steps {
                sh '''
                    docker build -t $IMAGEN .
                    minikube image load $IMAGEN
                '''
            }
        }
        stage('Retirar versión anterior') {
            steps {
                sh '''
                    kubectl delete deployment vtt --ignore-not-found
                    kubectl wait --for=delete pod -l app=vtt --timeout=120s || true
                '''
            }
        }
        stage('Desplegar en Kubernetes') {
            steps {
                sh '''
                    sed "s|IMAGEN|$IMAGEN|" k8s/deployment.yaml | kubectl apply -f -
                    kubectl apply -f k8s/service.yaml
                    kubectl rollout status deployment/vtt --timeout=300s
                '''
            }
        }
        stage('Comprobar') {
            steps {
                sh '''
                    kubectl get pods -o wide
                    kubectl get service vtt-service
                    curl -sf http://$(minikube ip):30080 > /dev/null
                    echo "VirtualTableTop responde en http://$(minikube ip):30080"
                '''
            }
        }
    }
}
