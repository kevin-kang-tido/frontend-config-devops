// =====================================================================
// CONFIGURATION PIPELINE (frontend-config)
// Trigger : started by the frontend project pipeline (NOT by a webhook,
//           otherwise its own push would start it again in a loop)
// Steps   : write the new image tag into the Deployment -> git push
//           -> GitHub webhook tells ArgoCD -> ArgoCD deploys
// =====================================================================
pipeline {
    agent any

    parameters {
        string(name: 'IMAGE_TAG', defaultValue: '', description: 'Image version from the project pipeline, e.g. 1.0.12')
    }

    options {
        disableConcurrentBuilds()
        buildDiscarder(logRotator(numToKeepStr: '20'))
    }

    environment {
        APP_NAME    = 'frontend'
        REGISTRY    = '34.55.173.61:8082'
        MANIFEST    = 'k8s/frontend-deployment.yaml'
        CONFIG_REPO = 'github.com/kevin-kang-tido/frontend-config-devops.git'
        BRANCH      = 'main'
        // Copy the parameter into a real environment variable so the sh steps always see it
        // (on the very first run of a new parameterized job the shell did not get it)
        IMAGE_TAG   = "${params.IMAGE_TAG}"
    }

    stages {
        stage('Validate') {
            steps {
                script {
                    if (!params.IMAGE_TAG?.trim()) {
                        error('IMAGE_TAG is empty. This job is started by the frontend pipeline.')
                    }
                }
            }
        }

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Update Image Tag') {
            steps {
                // 34.55.173.61:8082/frontend:1.0.5  ->  34.55.173.61:8082/frontend:<IMAGE_TAG>
                sh '''
                    sed -i -E "s#(image: ${REGISTRY}/${APP_NAME}):.*#\\1:${IMAGE_TAG}#" "$MANIFEST"
                    echo "----- new image line -----"
                    grep "image:" "$MANIFEST"

                    # BONUS (Helm): same tag in every environment's values file
                    for f in helm/values-*.yaml; do
                        [ -f "$f" ] || continue
                        sed -i -E "s#^(\\s*tag:\\s*).*#\\1\\"${IMAGE_TAG}\\"#" "$f"
                        echo "----- $f -----"
                        grep "tag:" "$f"
                    done
                '''
            }
        }

        stage('Push to Config Repo') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'github-creds',
                                                  usernameVariable: 'GIT_USER',
                                                  passwordVariable: 'GIT_TOKEN')]) {
                    sh '''
                        git config user.name  "Jenkins"
                        git config user.email "jenkins@ci.local"
                        git add "$MANIFEST" helm/
                        git commit -m "deploy: ${APP_NAME} ${IMAGE_TAG}" || echo "Nothing to commit"
                        git push "https://${GIT_USER}:${GIT_TOKEN}@${CONFIG_REPO}" HEAD:${BRANCH}
                    '''
                }
            }
        }
    }

    post {
        success { script { notifyTelegram('✅ CONFIG UPDATED') } }
        failure { script { notifyTelegram('❌ CONFIG FAILED') } }
    }
}

def notifyTelegram(String status) {
    withCredentials([string(credentialsId: 'telegram-bot-token', variable: 'TG_TOKEN'),
                     string(credentialsId: 'telegram-chat-id',   variable: 'TG_CHAT')]) {
        withEnv(["TG_TEXT=${status}\nJob: ${env.JOB_NAME} #${env.BUILD_NUMBER}\nNew tag: ${params.IMAGE_TAG}\nArgoCD will sync automatically.\n${env.BUILD_URL}"]) {
            sh '''
                curl -s -X POST "https://api.telegram.org/bot${TG_TOKEN}/sendMessage" \
                     --data-urlencode "chat_id=${TG_CHAT}" \
                     --data-urlencode "text=${TG_TEXT}" > /dev/null
            '''
        }
    }
}
