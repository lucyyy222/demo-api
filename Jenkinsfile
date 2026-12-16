pipeline {
  agent any

  environment {
    REGISTRY   = 'docker.io'
    IMAGE_NAME = 'lucy262626/demo-api-cicd'   // votre dépôt Docker Hub
    JEST_JUNIT_OUTPUT_DIR = 'reports'         // dossier du rapport JUnit
    // IMAGE_TAG (<build>-<commit 7 car.>) est calculé dans le stage Checkout
  }

  options {
    timeout(time: 30, unit: 'MINUTES')
    buildDiscarder(logRotator(numToKeepStr: '15'))
    disableConcurrentBuilds()
    skipDefaultCheckout(true)   // le checkout est fait dans le stage Checkout
  }

  stages {
    stage('Checkout') {
      steps {
        script {
          def scmVars = checkout scm   // réutilise la configuration du job
          env.IMAGE_TAG = "${env.BUILD_NUMBER}-${scmVars.GIT_COMMIT.substring(0, 7)}"
        }
        echo "Image construite : ${env.IMAGE_NAME}:${env.IMAGE_TAG}"
      }
    }

    stage('Install') {
      agent { docker { image 'node:22-alpine'; reuseNode true } }
      steps { sh 'npm ci' }
    }
    stage('Qualité') {
      parallel {
        stage('Lint') {
          agent { docker { image 'node:22-alpine'; reuseNode true } }
          steps { sh 'npm run lint' }
        }
        stage('Tests') {
          agent { docker { image 'node:22-alpine'; reuseNode true } }
          steps { sh 'npm test -- --reporters=default --reporters=jest-junit' }
          post { always { junit testResults: 'reports/*.xml', allowEmptyResults: true } }
        }
      }
    }

    stage('Build image') {
      steps {
        sh 'docker build --pull -t "$IMAGE_NAME:$IMAGE_TAG" .'
      }
    }

    stage('Scan sécurité') {
      steps {
        sh '''
          docker run --rm \
            -v /var/run/docker.sock:/var/run/docker.sock \
            -v trivy-cache:/root/.cache/ \
            aquasec/trivy:latest image \
            --exit-code 1 --severity CRITICAL --no-progress \
            "$IMAGE_NAME:$IMAGE_TAG"
        '''
      }
    }

    stage('Push') {
      when { branch 'main' }
      steps {
        withCredentials([usernamePassword(credentialsId: 'dockerhub-creds',
                                          usernameVariable: 'DOCKER_USER',
                                          passwordVariable: 'DOCKER_PASS')]) {
          sh '''
            echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin "$REGISTRY"
            docker push "$IMAGE_NAME:$IMAGE_TAG"
            docker tag "$IMAGE_NAME:$IMAGE_TAG" "$IMAGE_NAME:latest"
            docker push "$IMAGE_NAME:latest"
          '''
        }
      }
    }

    stage('Déploiement recette') {
      when { branch 'main' }
      steps {
        sh '''
          docker rm -f demo-api-recette || true
          docker run -d --name demo-api-recette --restart unless-stopped \
            -p 3001:3000 -e APP_VERSION="$IMAGE_TAG" \
            "$IMAGE_NAME:$IMAGE_TAG"
        '''
      }
    }

    stage('Smoke test') {
      when { branch 'main' }
      steps {
        sh '''
          for i in 1 2 3 4 5; do
            if docker exec demo-api-recette wget -qO- http://127.0.0.1:3000/health; then
              echo ""
              echo "Smoke test OK (essai $i)"
              exit 0
            fi
            echo "Essai $i : service pas encore prêt, nouvel essai dans 5 s"
            sleep 5
          done
          echo "Smoke test KO : /health ne répond pas"
          exit 1
        '''
      }
    }

    stage('Validation production') {
      when { branch 'main' }
      options { timeout(time: 15, unit: 'MINUTES') }
      steps {
        input message: 'Déployer cette version en production ?', ok: 'Déployer'
        echo "Déploiement en production (simulé) de ${env.IMAGE_NAME}:${env.IMAGE_TAG}"
      }
    }
  }

  post {
    always {
      sh 'docker logout "$REGISTRY" || true'
      cleanWs()
    }
    success {
      echo "SUCCÈS : pipeline terminé pour ${env.BRANCH_NAME} (image ${env.IMAGE_NAME}:${env.IMAGE_TAG})"
    }
    failure {
      echo "ÉCHEC : le pipeline a échoué sur ${env.BRANCH_NAME}, voir le stage en rouge"
    }
  }
}
