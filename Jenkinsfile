pipeline {
    agent any

    environment {
        DOCKERHUB_USERNAME = "shrinivas2616"
        IMAGE_NAME         = "hotstar-frontend"
        IMAGE_TAG          = "${BUILD_NUMBER}"
        DOCKER_USER        = "shrinivas2616"
        SONAR_PROJECT_KEY  = "hotstar-frontend"
        EKS_CLUSTER_NAME   = "hotstar-eks-cluster"
        AWS_REGION         = "ap-south-1"
    }

    tools {
        nodejs 'node18'
    }

    options {
        disableConcurrentBuilds()
        timestamps()
    }

    stages {

        stage('Git Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/chavansb/hotstar-frontend.git'
                echo "✅ Code checked out"
            }
        }

        stage('npm Install') {
            steps {
                sh '''
                    npm install
                    echo "✅ Dependencies installed"
                '''
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('sonarqube-server') {
                    sh '''
                        npx sonar-scanner \
                          -Dsonar.projectKey=${SONAR_PROJECT_KEY} \
                          -Dsonar.sources=src \
                          -Dsonar.host.url=${SONAR_HOST_URL} \
                          -Dsonar.login=${SONAR_AUTH_TOKEN}
                        echo "✅ SonarQube analysis done"
                    '''
                }
            }
        }

        stage('OWASP Dependency Check') {
            steps {
                withCredentials([string(
                    credentialsId: 'nvd-api-key',
                    variable: 'NVD_API_KEY'
                )]) {
                    dependencyCheck additionalArguments: """
                        --scan ./
                        --format HTML
                        --format XML
                        --out ./dependency-check-report
                        --prettyPrint
                        --nvdApiKey ${NVD_API_KEY}
                    """, odcInstallation: 'OWASP-DC'

                    dependencyCheckPublisher \
                        pattern: 'dependency-check-report/dependency-check-report.xml'

                    echo "✅ OWASP dependency check done"
                }
            }
        }

        stage('Trivy Filesystem Scan') {
            steps {
                sh '''
                    echo "🔍 Scanning filesystem..."
                    trivy fs . \
                      --severity HIGH,CRITICAL \
                      --format table \
                      --exit-code 0 \
                      --ignore-unfixed \
                      -o trivy-fs-report.txt

                    cat trivy-fs-report.txt
                    echo "✅ Trivy filesystem scan done"
                '''
            }
        }

        stage('Docker Build') {
            steps {
                sh '''
                    docker build -t ${DOCKER_USER}/${IMAGE_NAME}:${IMAGE_TAG} .
                    docker tag ${DOCKER_USER}/${IMAGE_NAME}:${IMAGE_TAG} \
                               ${DOCKER_USER}/${IMAGE_NAME}:latest
                    echo "✅ Docker image built: ${DOCKER_USER}/${IMAGE_NAME}:${IMAGE_TAG}"
                '''
            }
        }

        stage('Trivy Image Scan') {
            steps {
                sh '''
                    echo "🔍 Scanning Docker image..."
                    trivy image \
                      --severity HIGH,CRITICAL \
                      --format table \
                      --exit-code 0 \
                      --ignore-unfixed \
                      -o trivy-image-report.txt \
                      ${DOCKER_USER}/${IMAGE_NAME}:${IMAGE_TAG}

                    cat trivy-image-report.txt
                    echo "✅ Trivy image scan done"
                '''
            }
        }

        stage('Docker Scout Scan') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'DOCKER_CRED_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh '''
                        echo $DOCKER_PASS | docker login \
                          -u $DOCKER_CRED_USER --password-stdin

                        curl -fsSL https://raw.githubusercontent.com/docker/scout-cli/main/install.sh \
                          | sh -s -- -b /usr/local/bin 2>/dev/null || true

                        docker scout cves ${DOCKER_USER}/${IMAGE_NAME}:${IMAGE_TAG} \
                          --exit-code --only-severity critical || true

                        echo "✅ Docker Scout scan done"
                    '''
                }
            }
        }

        stage('Docker Push') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'DOCKER_CRED_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh '''
                        echo $DOCKER_PASS | docker login \
                          -u $DOCKER_CRED_USER --password-stdin
                        docker push ${DOCKER_USER}/${IMAGE_NAME}:${IMAGE_TAG}
                        docker push ${DOCKER_USER}/${IMAGE_NAME}:latest
                        echo "✅ Image pushed: ${DOCKER_USER}/${IMAGE_NAME}:${IMAGE_TAG}"
                    '''
                }
            }
        }

        stage('Update K8s Manifest') {
            steps {
                withCredentials([string(
                    credentialsId: 'github-token',
                    variable: 'GIT_TOKEN'
                )]) {
                    sh '''
                        git config user.email "jenkins@ci.com"
                        git config user.name "Jenkins CI"

                        sed -i "s|image: shrinivas2616/hotstar-frontend:.*|image: ${DOCKER_USER}/${IMAGE_NAME}:${IMAGE_TAG}|g" \
                          k8s/deployment.yaml

                        grep "image:" k8s/deployment.yaml

                        git add k8s/deployment.yaml
                        git commit -m "CI: update image tag to ${IMAGE_TAG} [skip ci]"
                        git push https://${GIT_TOKEN}@github.com/chavansb/hotstar-frontend.git main

                        echo "✅ K8s manifest updated with tag ${IMAGE_TAG}"
                    '''
                }
            }
        }

        stage('Deploy to Kubernetes (EKS)') {
            steps {
                withCredentials([[
                    $class: 'AmazonWebServicesCredentialsBinding',
                    credentialsId: 'aws-creds',
                    accessKeyVariable: 'AWS_ACCESS_KEY_ID',
                    secretKeyVariable: 'AWS_SECRET_ACCESS_KEY'
                ]]) {
                    sh '''
                        # Connect to EKS
                        aws eks update-kubeconfig \
                          --region ${AWS_REGION} \
                          --name ${EKS_CLUSTER_NAME}

                        export KUBECONFIG=/var/lib/jenkins/.kube/config

                        # Create namespace first
                        kubectl apply -f k8s/namespace.yaml

                        # Update image tag in deployment
                        sed -i "s|image: .*|image: ${DOCKER_USER}/${IMAGE_NAME}:${IMAGE_TAG}|g" \
                          k8s/deployment.yaml

                        cat k8s/deployment.yaml

                        # Apply manifests
                        kubectl apply -f k8s/deployment.yaml -n hotstar
                        kubectl apply -f k8s/service.yaml -n hotstar

                        echo "✅ Deployed to EKS"
                    '''
                }
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                    export KUBECONFIG=/var/lib/jenkins/.kube/config

                    echo "=== Checking Pods ==="
                    kubectl get pods -n hotstar -o wide

                    echo "=== Checking Services ==="
                    kubectl get svc -n hotstar

                    echo "=== Checking Deployment Status ==="
                    kubectl rollout status deployment/hotstar-deployment \
                      -n hotstar --timeout=120s

                    echo "✅ Deployment verified"
                '''
            }
        }

        stage('Fetch App URL') {
            steps {
                script {
                    env.APP_URL = sh(
                        script: """
                            export KUBECONFIG=/var/lib/jenkins/.kube/config
                            kubectl get svc hotstar-service -n hotstar \
                              -o jsonpath='{.status.loadBalancer.ingress[0].hostname}'
                        """,
                        returnStdout: true
                    ).trim()

                    echo "🌐 App URL: http://${env.APP_URL}"
                }
            }
        }

        stage('DAST Scan (OWASP ZAP)') {
            steps {
                script {
                    if (!env.APP_URL) {
                        error "❌ App URL not found — LoadBalancer may not be ready"
                    }

                    sh '''
                        echo "🔍 Running OWASP ZAP DAST scan on http://${APP_URL}"

                        docker run --rm -u 0 \
                          -v $(pwd):/zap/wrk/:rw \
                          ghcr.io/zaproxy/zaproxy:stable \
                          zap-baseline.py \
                          -t http://${APP_URL} \
                          -m 5 \
                          -I \
                          -r zap_report.html

                        echo "✅ OWASP ZAP scan complete"
                    '''
                }
            }
        }

        stage('Publish ZAP Report') {
            steps {
                publishHTML(target: [
                    allowMissing: false,
                    alwaysLinkToLastBuild: true,
                    keepAll: true,
                    reportDir: '.',
                    reportFiles: 'zap_report.html',
                    reportName: 'OWASP ZAP Report'
                ])
                archiveArtifacts artifacts: 'zap_report.html'
                echo "✅ ZAP report published"
            }
        }
    }

    post {
        success {
            echo """
            ========================================
            ✅ PIPELINE SUCCESS!
            Image: ${DOCKER_USER}/${IMAGE_NAME}:${BUILD_NUMBER}
            App URL: http://${env.APP_URL}
            Cluster: ${EKS_CLUSTER_NAME}
            ========================================
            """
        }
        failure {
            echo """
            ========================================
            ❌ PIPELINE FAILED
            Check logs above for details
            ========================================
            """
        }
        always {
            archiveArtifacts artifacts: '''
                trivy-fs-report.txt,
                trivy-image-report.txt,
                dependency-check-report/**
            ''', allowEmptyArchive: true

            sh "docker rmi ${DOCKER_USER}/${IMAGE_NAME}:${IMAGE_TAG} || true"
            sh "docker rmi ${DOCKER_USER}/${IMAGE_NAME}:latest || true"

            cleanWs()
        }
    }
}