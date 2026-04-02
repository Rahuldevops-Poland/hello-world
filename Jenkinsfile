// Jenkins Declarative Pipeline for Credit Risk Management application
// Project: React Frontend with Node.js Backend
// Deployment Target: Google Kubernetes Engine (GKE)
// Container Registry: Google Container Registry (GCR)

pipeline {
    // Agent for the entire pipeline. Can be overridden per stage.
    // Using 'any' allows Jenkins to pick an available agent.
    // For production, consider a dedicated agent with necessary tools or a Docker agent.
    agent any

    // Environment variables for the pipeline
    environment {
        // --- General Project Configuration ---
        PROJECT_NAME = "credit-risk-management"
        GCP_PROJECT_ID = "your gcp project oid" // TODO: Replace with your Google Cloud Project ID
        GCR_HOSTNAME = "gcr.io"
        IMAGE_NAME = "${GCR_HOSTNAME}/${GCP_PROJECT_ID}/${PROJECT_NAME}"
        IMAGE_TAG = "${env.BUILD_NUMBER}" // Using Jenkins build number as image tag for uniqueness
        GKE_CLUSTER_NAME = "your-gke-cluster-name" // TODO: Replace with your GKE Cluster Name
        GKE_CLUSTER_LOCATION = "your-gke-cluster-location" // TODO: e.g., us-central1-c
        GKE_NAMESPACE = "default" // TODO: Or a specific Kubernetes namespace

        // --- SonarQube Configuration ---
        SONAR_HOST_URL = "http://your-sonarqube-server.com" // TODO: Replace with your SonarQube server URL
        // SONAR_TOKEN will be fetched from Jenkins Credentials

        // --- OWASP ZAP Configuration ---
        // TODO: This URL should point to a running instance of your application (e.g., a staging environment)
        ZAP_TARGET_URL = "http://your-deployed-app-url.com"

        // --- Clair Configuration ---
        // Clair requires a running Clair server.
        CLAIR_SERVER_URL = "http://your-clair-server:6060" // TODO: Replace with your Clair server URL

        // --- Directory Structure ---
        TERRAFORM_DIR = "terraform" // Assumes IaC files are in a 'terraform' directory
        FRONTEND_DIR = "frontend" // Assumes React frontend code is in 'frontend' directory
        BACKEND_DIR = "backend" // Assumes Node.js backend code and Dockerfile are in 'backend' directory
    }

    // Define tools if configured globally in Jenkins (e.g., Node.js installations)
    // tools {
    //     nodejs 'NodeJS_18' // Example: Replace 'NodeJS_18' with the name of your Node.js installation
    // }

    stages {
        // Stage 1: Checkout Source Code
        stage('Checkout') {
            steps {
                script {
                    // Clean the workspace before checking out to ensure a fresh build
                    deleteDir()
                }
                // Checkout the source code from the SCM configured for the Jenkins job
                checkout scm
            }
        }

        // Stage 2: Environment Setup & Install Dependencies
        stage('Environment Setup & Dependencies') {
            // Use a Node.js Docker image for consistency and to ensure Node.js is available
            agent {
                docker {
                    image 'node:18-alpine'
                    args '-u 0:0' // Run as root to avoid potential permission issues in the container
                }
            }
            steps {
                script {
                    echo "Installing Node.js dependencies for backend..."
                    dir("${BACKEND_DIR}") {
                        sh 'npm install'
                    }
                    echo "Installing Node.js dependencies for frontend..."
                    dir("${FRONTEND_DIR}") {
                        sh 'npm install'
                    }
                }
            }
        }

        // Stage 3: Build Application
        stage('Build Application') {
            agent {
                docker {
                    image 'node:18-alpine'
                    args '-u 0:0'
                }
            }
            steps {
                script {
                    echo "Building frontend application..."
                    dir("${FRONTEND_DIR}") {
                        // Assumes a 'build' script is defined in frontend/package.json
                        sh 'npm run build'
                    }
                    // For Node.js backend, 'npm install' usually suffices as a build step
                    echo "Backend build (npm install) already completed in previous stage."
                }
            }
        }

        // Stage 4: Run Unit Tests
        stage('Unit Tests') {
            agent {
                docker {
                    image 'node:18-alpine'
                    args '-u 0:0'
                }
            }
            steps {
                script {
                    echo "Running backend unit tests..."
                    dir("${BACKEND_DIR}") {
                        // Assumes a 'test' script is defined in backend/package.json
                        sh 'npm test'
                    }
                    echo "Running frontend unit tests..."
                    dir("${FRONTEND_DIR}") {
                        // Assumes a 'test' script is defined in frontend/package.json
                        sh 'npm test'
                    }
                }
            }
        }

        // Stage 5: Secret Scanning (TruffleHog)
        stage('Secret Scanning (TruffleHog)') {
            // Use TruffleHog Docker image to scan the repository for secrets
            agent {
                docker {
                    image 'trufflesecurity/trufflehog:latest'
                    args '-u 0:0'
                }
            }
            steps {
                script {
                    echo "Scanning repository for secrets with TruffleHog..."
                    // '--fail' makes TruffleHog exit with a non-zero code if secrets are found, failing the stage
                    // '--no-verify-github-api-key' prevents API key verification if not needed
                    sh 'trufflehog filesystem --fail --no-verify-github-api-key .'
                }
            }
        }

        // Stage 6: IaC Scanning (tfsec)
        stage('IaC Scanning (tfsec)') {
            // Only run this stage if the 'terraform' directory exists
            when {
                expression {
                    fileExists("${TERRAFORM_DIR}")
                }
            }
            // Use tfsec Docker image to scan Infrastructure as Code files
            agent {
                docker {
                    image 'aquasec/tfsec:latest'
                    args '-u 0:0'
                }
            }
            steps {
                script {
                    echo "Scanning Infrastructure as Code with tfsec..."
                    dir("${TERRAFORM_DIR}") {
                        // tfsec will exit with a non-zero code if issues are found, failing the stage
                        sh 'tfsec .'
                    }
                }
            }
        }

        // Stage 7: SAST (SonarQube)
        stage('SAST (SonarQube)') {
            // Use SonarQube Scanner CLI Docker image
            agent {
                docker {
                    image 'sonarsource/sonar-scanner-cli:latest'
                    args '-u 0:0'
                }
            }
            steps {
                // Securely fetch SonarQube token from Jenkins Credentials
                withCredentials([string(credentialsId: 'SONAR_TOKEN', variable: 'SONAR_TOKEN')]) {
                    script {
                        echo "Running SonarQube static analysis..."
                        // Execute SonarQube scan
                        // -Dsonar.projectKey: Unique key for your project in SonarQube
                        // -Dsonar.sources: Directory to analyze ('.' for current directory)
                        // -Dsonar.host.url: URL of your SonarQube server
                        // -Dsonar.login: Authentication token for SonarQube
                        // -Dsonar.working.directory: Writable directory for SonarQube's temporary files
                        sh """
                            sonar-scanner \
                                -Dsonar.projectKey=${PROJECT_NAME} \
                                -Dsonar.sources=. \
                                -Dsonar.host.url=${SONAR_HOST_URL} \
                                -Dsonar.login=${SONAR_TOKEN} \
                                -Dsonar.working.directory=.sonar \
                                -Dsonar.javascript.linter.eslint.reportPaths=eslint-report.json \
                                -Dsonar.typescript.linter.eslint.reportPaths=eslint-report.json
                        """
                        // Note: For a React/Node.js project, you might need to configure
                        // 'sonar-project.properties' or pass more specific properties
                        // to analyze both frontend and backend code effectively.
                    }
                }
            }
        }

        // Stage 8: SCA (Dependency Scanning - npm audit)
        stage('SCA (npm audit)') {
            agent {
                docker {
                    image 'node:18-alpine'
                    args '-u 0:0'
                }
            }
            steps {
                script {
                    echo "Running npm audit for backend dependencies..."
                    dir("${BACKEND_DIR}") {
                        // '|| true' prevents the pipeline from failing immediately if vulnerabilities are found.
                        // You should add a post-processing step to analyze 'npm-audit-backend-results.json'
                        // and decide whether to fail the build based on severity.
                        sh 'npm audit --json > npm-audit-backend-results.json || true'
                    }
                    echo "Running npm audit for frontend dependencies..."
                    dir("${FRONTEND_DIR}") {
                        sh 'npm audit --json > npm-audit-frontend-results.json || true'
                    }
                }
            }
        }

        // Stage 9: Container Build & Push
        stage('Container Build & Push') {
            // Use a Docker-in-Docker image to build and push Docker images
            agent {
                docker {
                    image 'docker:latest'
                    args '-u 0:0 -v /var/run/docker.sock:/var/run/docker.sock' // Mount Docker socket
                }
            }
            steps {
                script {
                    echo "Authenticating to Google Container Registry..."
                    // Securely fetch GCP service account key from Jenkins Credentials
                    withCredentials([file(credentialsId: 'GCP_CREDENTIALS_ID', variable: 'GCP_KEY_FILE')]) {
                        // Activate service account for gcloud commands
                        sh "gcloud auth activate-service-account --key-file=${GCP_KEY_FILE}"
                        // Configure Docker to use gcloud for GCR authentication
                        sh "gcloud auth configure-docker ${GCR_HOSTNAME}"
                    }

                    echo "Building Docker image for the Node.js backend..."
                    // Assumes Dockerfile is located in the backend directory
                    dir("${BACKEND_DIR}") {
                        sh "docker build -t ${IMAGE_NAME}:${IMAGE_TAG} ."
                    }

                    echo "Pushing Docker image to Google Container Registry..."
                    sh "docker push ${IMAGE_NAME}:${IMAGE_TAG}"
                }
            }
        }

        // Stage 10: Container Scanning (Clair)
        stage('Container Scanning (Clair)') {
            // Use a base Alpine image to install necessary tools for Clair scanner
            agent {
                docker {
                    image 'alpine/git:latest' // A lightweight image with git, suitable for installing curl
                    args '-u 0:0'
                }
            }
            steps {
                script {
                    echo "Installing clair-scanner..."
                    // Install curl to download clair-scanner
                    sh """
                        set -e -o pipefail
                        apk add --no-cache curl
                        curl -L https://github.com/arminc/clair-scanner/releases/download/v12.0.0/clair-scanner_linux_amd64 -o /usr/local/bin/clair-scanner
                        chmod +x /usr/local/bin/clair-scanner
                    """
                    echo "Pulling image for Clair scan..."
                    // Pull the image to be scanned (if not already available locally from previous stage)
                    sh "docker pull ${IMAGE_NAME}:${IMAGE_TAG}"

                    echo "Running Clair container vulnerability scan..."
                    // Run Clair scan against the built Docker image
                    // Note: This requires a running Clair server accessible at CLAIR_SERVER_URL.
                    // '--threshold=High' will fail the scan if High severity vulnerabilities are found.
                    // Adjust threshold as needed. '|| true' is added to prevent pipeline failure if vulnerabilities are found,
                    // but you should configure Clair to fail based on your security policies.
                    sh "clair-scanner --clair=${CLAIR_SERVER_URL} --threshold=High ${IMAGE_NAME}:${IMAGE_TAG} || true"
                }
            }
        }

        // Stage 11: Deploy to GKE
        stage('Deploy to GKE') {
            // Use Google Cloud SDK Docker image which includes gcloud and kubectl
            agent {
                docker {
                    image 'google/cloud-sdk:latest'
                    args '-u 0:0'
                }
            }
            steps {
                script {
                    echo "Authenticating to GCP and GKE cluster..."
                    // Securely fetch GCP service account key from Jenkins Credentials
                    withCredentials([file(credentialsId: 'GCP_CREDENTIALS_ID', variable: 'GCP_KEY_FILE')]) {
                        sh "gcloud auth activate-service-account --key-file=${GCP_KEY_FILE}"
                        sh "gcloud config set project ${GCP_PROJECT_ID}"
                        // Get kubectl credentials for the GKE cluster
                        sh "gcloud container clusters get-credentials ${GKE_CLUSTER_NAME} --zone ${GKE_CLUSTER_LOCATION} --project ${GCP_PROJECT_ID}"
                    }

                    echo "Deploying application to GKE..."
                    // Apply Kubernetes deployment manifest
                    // Assumes a 'k8s/deployment.yaml' file exists in the repository root
                    // The 'sed' command replaces a placeholder in the YAML with the actual image name and tag
                    sh """
                        set -e -o pipefail
                        cp k8s/deployment.yaml k8s/deployment.yaml.tmp
                        sed -i "s|YOUR_IMAGE_PLACEHOLDER|${IMAGE_NAME}:${IMAGE_TAG}|g" k8s/deployment.yaml.tmp
                        kubectl apply -f k8s/deployment.yaml.tmp --namespace ${GKE_NAMESPACE}
                        kubectl rollout status deployment/${PROJECT_NAME}-deployment --namespace ${GKE_NAMESPACE}
                        rm k8s/deployment.yaml.tmp
                    """
                    // Note: The deployment name 'credit-risk-management-deployment' is assumed based on PROJECT_NAME.
                    // Adjust 'deployment/${PROJECT_NAME}-deployment' if your deployment name differs.
                }
            }
        }

        // Stage 12: DAST (OWASP ZAP)
        stage('DAST (OWASP ZAP)') {
            // This stage requires the application to be running and accessible at ZAP_TARGET_URL.
            // For a real-world scenario, this might be a separate pipeline or run against a staging environment.
            agent {
                docker {
                    image 'owasp/zap2docker-stable' // Use OWASP ZAP Docker image
                    args '-u 0:0'
                }
            }
            steps {
                script {
                    echo "Running OWASP ZAP Baseline Scan against ${ZAP_TARGET_URL}..."
                    // Run ZAP Baseline Scan. This spiders the target and passively scans.
                    // For more comprehensive scanning, consider full scan or API scan.
                    // '|| true' prevents pipeline failure if ZAP finds issues,
                    // but you should configure ZAP to fail based on severity and policy.
                    sh """
                        set -e -o pipefail
                        zap-baseline.py -t ${ZAP_TARGET_URL} -r zap_baseline_report.html || true
                    """
                    // You can archive the 'zap_baseline_report.html' as a build artifact
                    // archiveArtifacts artifacts: 'zap_baseline_report.html', fingerprint: true
                }
            }
        }
    }

    // Post-build actions
    post {
        always {
            // Clean up the workspace after every build (success or failure)
            script {
                echo "Cleaning up workspace..."
                deleteDir()
            }
        }
        success {
            echo 'Pipeline finished successfully!'
        }
        failure {
            echo 'Pipeline failed!'
        }
        unstable {
            echo 'Pipeline finished with unstable results (e.g., some tests failed, but build passed).'
        }
    }
}