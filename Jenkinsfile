#!/usr/bin/env groovy

/**
 * Enterprise CI/CD Pipeline
 *
 * Multi-stage pipeline with:
 * - Docker containerization
 * - Automated testing
 * - Security scanning
 * - Multi-environment deployment
 */

pipeline {
    agent any

    options {
        // Keep last 10 builds
        buildDiscarder(logRotator(numToKeepStr: '10'))

        // Timeout after 30 minutes
        timeout(time: 30, unit: 'MINUTES')

        // Disable concurrent builds
        disableConcurrentBuilds()

        // Timestamps in console output
        timestamps()
    }

    environment {
        // Docker configuration
        DOCKER_REGISTRY = 'docker.io'
        DOCKER_IMAGE = 'myorg/nodejs-app'
        DOCKER_CREDENTIALS = credentials('docker-credentials')

        // Application configuration
        APP_NAME = 'nodejs-microservice'
        APP_PORT = '3000'

        // Version tagging
        VERSION = "${env.BUILD_NUMBER}"
        GIT_COMMIT_SHORT = sh(
            script: "git rev-parse --short HEAD",
            returnStdout: true
        ).trim()
        IMAGE_TAG = "${VERSION}-${GIT_COMMIT_SHORT}"

        // Kubernetes configuration
        KUBECONFIG = credentials('kubeconfig')
        K8S_NAMESPACE_STAGING = 'staging'
        K8S_NAMESPACE_PROD = 'production'

        // Security scanning
        TRIVY_SEVERITY = 'HIGH,CRITICAL'

        // Notification
        SLACK_CHANNEL = '#devops-alerts'
    }

    parameters {
        choice(
            name: 'DEPLOY_ENV',
            choices: ['staging', 'production', 'both'],
            description: 'Target deployment environment'
        )
        booleanParam(
            name: 'SKIP_TESTS',
            defaultValue: false,
            description: 'Skip test execution (not recommended)'
        )
        booleanParam(
            name: 'RUN_SECURITY_SCAN',
            defaultValue: true,
            description: 'Run security vulnerability scan'
        )
    }

    stages {
        stage('Initialize') {
            steps {
                script {
                    echo "========================================="
                    echo "Pipeline Initialization"
                    echo "========================================="
                    echo "Build Number: ${env.BUILD_NUMBER}"
                    echo "Git Commit: ${GIT_COMMIT_SHORT}"
                    echo "Docker Image: ${DOCKER_IMAGE}:${IMAGE_TAG}"
                    echo "Deploy Target: ${params.DEPLOY_ENV}"
                    echo "========================================="
                }

                // Clean workspace
                cleanWs()

                // Checkout code
                checkout scm
            }
        }

        stage('Build') {
            steps {
                script {
                    echo "Building Docker image..."

                    dir('app') {
                        // Build Docker image with build args
                        sh """
                            docker build \
                                --build-arg BUILD_DATE=\$(date -u +'%Y-%m-%dT%H:%M:%SZ') \
                                --build-arg VERSION=${IMAGE_TAG} \
                                --build-arg VCS_REF=${GIT_COMMIT_SHORT} \
                                -t ${DOCKER_IMAGE}:${IMAGE_TAG} \
                                -t ${DOCKER_IMAGE}:latest \
                                .
                        """

                        echo "✓ Docker image built successfully"
                    }
                }
            }
        }

        stage('Test') {
            when {
                expression { params.SKIP_TESTS == false }
            }

            parallel {
                stage('Unit Tests') {
                    steps {
                        script {
                            echo "Running unit tests..."

                            sh """
                                docker run --rm \
                                    -v \$(pwd)/app:/app \
                                    -w /app \
                                    ${DOCKER_IMAGE}:${IMAGE_TAG} \
                                    npm run test:unit
                            """

                            echo "✓ Unit tests passed"
                        }
                    }
                }

                stage('Integration Tests') {
                    steps {
                        script {
                            echo "Running integration tests..."

                            sh """
                                docker run --rm \
                                    -v \$(pwd)/app:/app \
                                    -w /app \
                                    -e NODE_ENV=test \
                                    ${DOCKER_IMAGE}:${IMAGE_TAG} \
                                    npm run test:integration
                            """

                            echo "✓ Integration tests passed"
                        }
                    }
                }

                stage('Code Coverage') {
                    steps {
                        script {
                            echo "Generating code coverage report..."

                            sh """
                                docker run --rm \
                                    -v \$(pwd)/app:/app \
                                    -w /app \
                                    ${DOCKER_IMAGE}:${IMAGE_TAG} \
                                    npm run test:coverage
                            """

                            // Publish coverage report
                            publishHTML([
                                reportDir: 'app/coverage',
                                reportFiles: 'index.html',
                                reportName: 'Code Coverage Report'
                            ])

                            echo "✓ Code coverage report generated"
                        }
                    }
                }
            }
        }

        stage('Security Scan') {
            when {
                expression { params.RUN_SECURITY_SCAN == true }
            }

            parallel {
                stage('Container Vulnerability Scan') {
                    steps {
                        script {
                            echo "Scanning Docker image for vulnerabilities..."

                            // Install Trivy if not available
                            sh '''
                                if ! command -v trivy &> /dev/null; then
                                    wget -qO - https://aquasecurity.github.io/trivy-repo/deb/public.key | sudo apt-key add -
                                    echo "deb https://aquasecurity.github.io/trivy-repo/deb $(lsb_release -sc) main" | sudo tee -a /etc/apt/sources.list.d/trivy.list
                                    sudo apt-get update
                                    sudo apt-get install trivy
                                fi
                            '''

                            // Run Trivy scan
                            sh """
                                trivy image \
                                    --severity ${TRIVY_SEVERITY} \
                                    --exit-code 0 \
                                    --no-progress \
                                    --format json \
                                    --output trivy-report.json \
                                    ${DOCKER_IMAGE}:${IMAGE_TAG}
                            """

                            // Archive security report
                            archiveArtifacts artifacts: 'trivy-report.json'

                            echo "✓ Security scan completed"
                        }
                    }
                }

                stage('Dependency Audit') {
                    steps {
                        script {
                            echo "Auditing npm dependencies..."

                            dir('app') {
                                sh """
                                    docker run --rm \
                                        -v \$(pwd):/app \
                                        -w /app \
                                        ${DOCKER_IMAGE}:${IMAGE_TAG} \
                                        npm audit --audit-level=moderate
                                """
                            }

                            echo "✓ Dependency audit completed"
                        }
                    }
                }
            }
        }

        stage('Code Quality Analysis') {
            steps {
                script {
                    echo "Running SonarQube analysis..."

                    // Run SonarQube scanner
                    withSonarQubeEnv('SonarQube') {
                        sh """
                            docker run --rm \
                                -v \$(pwd)/app:/app \
                                -w /app \
                                sonarsource/sonar-scanner-cli \
                                -Dsonar.projectKey=${APP_NAME} \
                                -Dsonar.sources=src \
                                -Dsonar.tests=tests \
                                -Dsonar.javascript.lcov.reportPaths=coverage/lcov.info
                        """
                    }

                    echo "✓ Code quality analysis completed"
                }
            }
        }

        stage('Quality Gate') {
            steps {
                script {
                    echo "Checking quality gate status..."

                    timeout(time: 5, unit: 'MINUTES') {
                        waitForQualityGate abortPipeline: true
                    }

                    echo "✓ Quality gate passed"
                }
            }
        }

        stage('Push to Registry') {
            steps {
                script {
                    echo "Pushing Docker image to registry..."

                    // Login to Docker registry
                    sh """
                        echo ${DOCKER_CREDENTIALS_PSW} | docker login ${DOCKER_REGISTRY} -u ${DOCKER_CREDENTIALS_USR} --password-stdin
                    """

                    // Push images
                    sh """
                        docker push ${DOCKER_IMAGE}:${IMAGE_TAG}
                        docker push ${DOCKER_IMAGE}:latest
                    """

                    // Logout
                    sh "docker logout ${DOCKER_REGISTRY}"

                    echo "✓ Image pushed: ${DOCKER_IMAGE}:${IMAGE_TAG}"
                }
            }
        }

        stage('Deploy to Staging') {
            when {
                expression {
                    params.DEPLOY_ENV == 'staging' || params.DEPLOY_ENV == 'both'
                }
            }

            steps {
                script {
                    echo "Deploying to staging environment..."

                    sh """
                        export KUBECONFIG=${KUBECONFIG}

                        # Update image tag in deployment
                        sed -i 's|IMAGE_TAG|${IMAGE_TAG}|g' k8s/staging/deployment.yaml

                        # Apply Kubernetes manifests
                        kubectl apply -f k8s/staging/ -n ${K8S_NAMESPACE_STAGING}

                        # Wait for rollout
                        kubectl rollout status deployment/${APP_NAME} -n ${K8S_NAMESPACE_STAGING} --timeout=5m

                        # Verify deployment
                        kubectl get pods -n ${K8S_NAMESPACE_STAGING} -l app=${APP_NAME}
                    """

                    echo "✓ Deployed to staging successfully"
                }
            }
        }

        stage('Staging Smoke Tests') {
            when {
                expression {
                    params.DEPLOY_ENV == 'staging' || params.DEPLOY_ENV == 'both'
                }
            }

            steps {
                script {
                    echo "Running smoke tests on staging..."

                    sh """
                        # Get staging service URL
                        STAGING_URL=\$(kubectl get svc ${APP_NAME} -n ${K8S_NAMESPACE_STAGING} -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')

                        # Health check
                        curl -f http://\${STAGING_URL}/health || exit 1

                        # Basic API tests
                        curl -f http://\${STAGING_URL}/api/status || exit 1
                    """

                    echo "✓ Smoke tests passed"
                }
            }
        }

        stage('Approve Production Deployment') {
            when {
                expression {
                    params.DEPLOY_ENV == 'production' || params.DEPLOY_ENV == 'both'
                }
            }

            steps {
                script {
                    echo "Waiting for production deployment approval..."

                    timeout(time: 30, unit: 'MINUTES') {
                        input message: 'Deploy to production?',
                              ok: 'Deploy',
                              submitter: 'admin,devops-lead'
                    }

                    echo "✓ Production deployment approved"
                }
            }
        }

        stage('Deploy to Production') {
            when {
                expression {
                    params.DEPLOY_ENV == 'production' || params.DEPLOY_ENV == 'both'
                }
            }

            steps {
                script {
                    echo "Deploying to production environment..."

                    sh """
                        export KUBECONFIG=${KUBECONFIG}

                        # Update image tag in deployment
                        sed -i 's|IMAGE_TAG|${IMAGE_TAG}|g' k8s/production/deployment.yaml

                        # Apply Kubernetes manifests
                        kubectl apply -f k8s/production/ -n ${K8S_NAMESPACE_PROD}

                        # Wait for rollout
                        kubectl rollout status deployment/${APP_NAME} -n ${K8S_NAMESPACE_PROD} --timeout=10m

                        # Verify deployment
                        kubectl get pods -n ${K8S_NAMESPACE_PROD} -l app=${APP_NAME}
                    """

                    echo "✓ Deployed to production successfully"
                }
            }
        }

        stage('Production Verification') {
            when {
                expression {
                    params.DEPLOY_ENV == 'production' || params.DEPLOY_ENV == 'both'
                }
            }

            steps {
                script {
                    echo "Verifying production deployment..."

                    sh """
                        # Get production service URL
                        PROD_URL=\$(kubectl get svc ${APP_NAME} -n ${K8S_NAMESPACE_PROD} -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')

                        # Health checks
                        for i in {1..5}; do
                            curl -f http://\${PROD_URL}/health && break || sleep 10
                        done

                        # Verify metrics
                        curl -f http://\${PROD_URL}/metrics || exit 1
                    """

                    echo "✓ Production verification successful"
                }
            }
        }
    }

    post {
        always {
            echo "Pipeline execution completed"

            // Clean up Docker images
            sh """
                docker image prune -f
            """
        }

        success {
            echo "✓ Pipeline succeeded!"

            // Send success notification
            script {
                if (env.SLACK_WEBHOOK) {
                    slackSend(
                        color: 'good',
                        channel: SLACK_CHANNEL,
                        message: """
                            ✓ Pipeline Success
                            Job: ${env.JOB_NAME}
                            Build: ${env.BUILD_NUMBER}
                            Image: ${DOCKER_IMAGE}:${IMAGE_TAG}
                            Duration: ${currentBuild.durationString}
                            ${env.BUILD_URL}
                        """
                    )
                }
            }
        }

        failure {
            echo "✗ Pipeline failed!"

            // Send failure notification
            script {
                if (env.SLACK_WEBHOOK) {
                    slackSend(
                        color: 'danger',
                        channel: SLACK_CHANNEL,
                        message: """
                            ✗ Pipeline Failed
                            Job: ${env.JOB_NAME}
                            Build: ${env.BUILD_NUMBER}
                            Stage: ${env.STAGE_NAME}
                            ${env.BUILD_URL}console
                        """
                    )
                }
            }
        }

        unstable {
            echo "⚠ Pipeline unstable"
        }
    }
}
