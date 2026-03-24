// Jenkinsfile (Declarative Pipeline)

// This pipeline is designed for a Java Maven application, containerized with Docker,
// analyzed by SonarQube, and deployed to Kubernetes.

pipeline {
    // Agent definition: Use a Docker agent with necessary tools pre-installed or install them.
    // For a production setup, consider a custom Docker image with Java, Maven, Docker CLI, kubectl, and SonarQube Scanner.
    // Running as 'root' with Docker socket mounted is convenient for demonstration but less secure.
    // In production, consider a dedicated Jenkins agent with Docker group permissions for a non-root user.
    agent {
        docker {
            image 'maven:3.9.5-eclipse-temurin-17' // Base image with Java 17 and Maven
            args '-v /var/run/docker.sock:/var/run/docker.sock -u root' // Mount Docker socket for building images
        }
    }

    // Global environment variables for the pipeline
    environment {
        // Application specific details
        APP_NAME = "java-app" // Name of your application artifact and Docker image
        // Use Jenkins build number for unique Docker image tags.
        APP_VERSION = "1.0.${env.BUILD_NUMBER}" // Example: 1.0.123
        DOCKER_REGISTRY = "your-docker-registry.com" // e.g., "docker.io", "gcr.io/your-project", "myregistry.azurecr.io"
        DOCKER_IMAGE = "${DOCKER_REGISTRY}/${APP_NAME}:${APP_VERSION}"
        // Jenkins credential ID for Docker Hub or private registry (username/password kind)
        // This ID refers to a credential configured in Jenkins global credentials.
        DOCKER_CREDENTIALS_ID = "dockerhub-credentials" // Replace with your Jenkins credential ID

        // SonarQube specific variables
        // This must match the name of the SonarQube Scanner tool configured in Jenkins (Manage Jenkins -> Tools).
        SONAR_SCANNER_HOME = tool 'SonarQubeScanner' // Replace with your configured SonarQube Scanner tool name if not using Maven plugin exclusively
        // SONAR_TOKEN and SONAR_HOST_URL are automatically injected by `withSonarQubeEnv`
        // if the SonarQube server is configured in Jenkins under "Manage Jenkins" -> "Configure System".

        // Kubernetes deployment variables
        // Jenkins credential ID for a Kubeconfig file (secret file kind)
        KUBERNETES_CREDENTIALS_ID = "kubeconfig-credentials" // Replace with your Jenkins credential ID
        K8S_NAMESPACE = "default" // Kubernetes namespace for deployment
        // Path to your Kubernetes deployment manifest within the repository
        K8S_DEPLOYMENT_FILE = "kubernetes/deployment.yaml"
    }

    // Define tools that need to be pre-configured in Jenkins (Manage Jenkins -> Global Tool Configuration)
    // Note: If using the 'maven' Docker agent, these tools might already be available inside the container.
    // However, it's good practice to specify them if you rely on specific versions.
    tools {
        jdk 'JDK_17'    // Name of your JDK 17 installation in Jenkins
        maven 'M3'      // Name of your Maven 3.x installation in Jenkins
    }

    stages {
        stage('Checkout Source Code') {
            steps {
                script {
                    echo "Cloning repository: https://github.com/Rahuldevops-Poland/hello-world.git"
                    // Checkout the 'main' branch from the specified Git repository.
                    // If your repository requires authentication, add credentialsId parameter.
                    git branch: 'main', url: 'https://github.com/Rahuldevops-Poland/hello-world.git'
                }
            }
        }

        stage('Build & Unit Tests') {
            steps {
                script {
                    echo "Building the Java application with Maven..."
                    // Use the configured Maven tool to clean, compile, and run unit tests.
                    // 'mvn clean install' will download dependencies, compile code, run unit tests,
                    // and package the application into a JAR/WAR file.
                    sh "${tools.maven}/bin/mvn clean install -DskipITs" // Skip integration tests for this stage
                    echo "Maven build and unit tests completed."
                }
                // Archive JUnit test results for display in Jenkins UI
                // Adjust path if your test results are in a different location.
                junit '**/target/surefire-reports/*.xml'
            }
        }

        stage('SAST - SonarQube Analysis') {
            // This stage requires the SonarQube server to be configured in Jenkins
            // under "Manage Jenkins" -> "Configure System" -> "SonarQube servers".
            // The name used in `withSonarQubeEnv` must match the configured server name.
            steps {
                withSonarQubeEnv('SonarQube-Server') { // Replace 'SonarQube-Server' with your configured SonarQube server name
                    script {
                        echo "Running SonarQube static analysis with Maven plugin..."
                        // Execute Maven SonarQube plugin.
                        // Ensure the SonarQube plugin is configured in your project's pom.xml,
                        // or provide properties via the command line.
                        sh "${tools.maven}/bin/mvn sonar:sonar \
                            -Dsonar.projectKey=${APP_NAME} \
                            -Dsonar.sources=src/main \
                            -Dsonar.java.binaries=target/classes \
                            -Dsonar.host.url=${SONAR_HOST_URL} \
                            -Dsonar.login=${SONAR_TOKEN}"
                        // SONAR_HOST_URL and SONAR_TOKEN are automatically injected by `withSonarQubeEnv`.
                    }
                }
                // (Optional) Add a quality gate check here to fail the pipeline if SonarQube quality gate fails.
                // timeout(time: 5, unit: 'MINUTES') {
                //     waitForQualityGate abortPipeline: true
                // }
            }
        }

        stage('Containerize') {
            steps {
                script {
                    echo "Building Docker image: ${DOCKER_IMAGE}"
                    // Assuming Dockerfile is located in the root of the repository.
                    // If not, specify the context path (e.g., `docker build -t ${DOCKER_IMAGE} -f backend/Dockerfile backend`).
                    // Ensure your Dockerfile copies the JAR/WAR from target/ directory.
                    sh "docker build -t ${DOCKER_IMAGE} ."
                }
            }
        }

        stage('Publish Docker Image') {
            // Authenticate and push the Docker image to the specified registry.
            steps {
                // `withCredentials` block securely retrieves credentials from Jenkins.
                withCredentials([usernamePassword(credentialsId: env.DOCKER_CREDENTIALS_ID, usernameVariable: 'DOCKER_USERNAME', passwordVariable: 'DOCKER_PASSWORD')]) {
                    script {
                        echo "Logging into Docker Registry: ${DOCKER_REGISTRY}"
                        sh "echo $DOCKER_PASSWORD | docker login ${DOCKER_REGISTRY} -u $DOCKER_USERNAME --password-stdin"
                        echo "Pushing Docker image: ${DOCKER_IMAGE}"
                        sh "docker push ${DOCKER_IMAGE}"
                        sh "docker logout ${DOCKER_REGISTRY}" // Log out for security
                    }
                }
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                // `withCredentials` block securely exposes the kubeconfig file.
                withCredentials([kubeconfig(credentialsId: env.KUBERNETES_CREDENTIALS_ID)]) {
                    script {
                        echo "Deploying to Kubernetes namespace: ${K8S_NAMESPACE}"
                        // Dynamically update the image tag in the Kubernetes deployment manifest.
                        // Using `sed -i` for in-place replacement. This assumes a placeholder like `APP_NAME:APP_VERSION`
                        // in your `kubernetes/deployment.yaml` file.
                        // For more robust templating, consider `envsubst`, Helm, or Kustomize.
                        // The regex should match the image name from your deployment file.
                        sh "sed -i 's|image: ${APP_NAME}:.*|image: ${DOCKER_IMAGE}|g' ${K8S_DEPLOYMENT_FILE}"
                        // Apply the updated Kubernetes manifest using kubectl.
                        // $KUBECONFIG_PATH is automatically set by the `kubeconfig` credential.
                        sh "kubectl --kubeconfig=$KUBECONFIG_PATH apply -f ${K8S_DEPLOYMENT_FILE} -n ${K8S_NAMESPACE}"
                        echo "Deployment to Kubernetes initiated for image: ${DOCKER_IMAGE}"
                    }
                }
            }
        }
    }

    // Post-build actions: These run after all stages, regardless of their success or failure.
    post {
        always {
            echo "Pipeline finished."
            // Clean up the workspace to free up disk space and ensure clean builds.
            cleanWs()
        }
        success {
            echo "Pipeline succeeded! Application ${APP_NAME}:${APP_VERSION} deployed to Kubernetes."
            // Add success notifications (e.g., Slack, Email) here.
        }
        failure {
            echo "Pipeline failed! Check logs for details."
            // Add failure notifications (e.g., Slack, Email) here.
        }
        unstable {
            echo "Pipeline is unstable (e.g., tests passed but SonarQube quality gate failed, or static analysis warnings)."
        }
    }
}

// --- Example Dockerfile (in your project root) ---
// This Dockerfile would typically be used to build your Java application into an image.
/*
# Use a base image with Java runtime
FROM eclipse-temurin:17-jre-focal

# Set the working directory inside the container
WORKDIR /app

# Copy the built JAR/WAR file from your Maven target directory into the container
# Ensure the `build` stage of your pipeline has produced this artifact.
COPY target/your-application-name.jar /app/app.jar

# Expose the port your application listens on
EXPOSE 8080

# Define the command to run your application
ENTRYPOINT ["java", "-jar", "app.jar"]
*/

// --- Example Kubernetes Deployment Manifest (kubernetes/deployment.yaml) ---
// This file should exist in your repository at the specified path (`K8S_DEPLOYMENT_FILE`).
// Ensure the `image` field has a placeholder that the `sed` command can replace.
/*
apiVersion: apps/v1
kind: Deployment
metadata:
  name: java-app-deployment
  labels:
    app: java-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: java-app
  template:
    metadata:
      labels:
        app: java-app
    spec:
      containers:
      - name: java-app
        image: java-app:placeholder-version # This placeholder will be replaced by the Jenkins pipeline
        ports:
        - containerPort: 8080 # Your application's port
        env:
        # Example environment variables, perhaps from Kubernetes secrets
        - name: DB_HOST
          valueFrom:
            secretKeyRef:
              name: app-secrets
              key: db_host
        resources:
          limits:
            cpu: "500m"
            memory: "1Gi"
          requests:
            cpu: "250m"
            memory: "512Mi"
---
apiVersion: v1
kind: Service
metadata:
  name: java-app-service
spec:
  selector:
    app: java-app
  ports:
    - protocol: TCP
      port: 80          # Service exposed port
      targetPort: 8080  # Container target port
  type: LoadBalancer    # Or ClusterIP, NodePort depending on your exposure needs
*/