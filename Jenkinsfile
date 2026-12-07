pipeline {
    agent any

    environment {
        NETLIFY_SITE_ID = '19f6c81a-6e5b-4274-883f-415621095e5d'
        NETLIFY_AUTH_TOKEN = credentials('Netlify-token')
    }

    stages {
        
        stage('Build') {
            agent {
                docker {
                image 'node:18-alpine'
                reuseNode true
                }
            }
            steps {
                sh '''
                    ls -la
                    node --version
                    npm --version
                    npm ci
                    npm run build
                    ls -la
                '''
            }
        }
        
        stage('Tests') {
            parallel {
                stage('Unit Test'){
                    agent {
                        docker {
                        image 'node:18-alpine'
                        reuseNode true
                        }
                    }
                    steps {
                        sh '''
                        echo "test stage"
                        test -f build/index.html
                        CI=true npm test 
                        '''
                    }
                    post {
                        always {
                            junit 'jest-results/junit.xml'
                    }
                    }
                }
                stage('E2E') {
                    agent {
                        docker {
                        image 'mcr.microsoft.com/playwright:v1.63.0-noble'
                        reuseNode true

                        }
                    }
                    steps {
                        sh '''
                        npm install serve
                        node_modules/.bin/serve -s build &
                        sleep 1
                        CI=true npx playwright test --reporter=html
                        '''
                    }
                    post {
                        always {
                            publishHTML(target: [
                                allowMissing: false,
                                alwaysLinkToLastBuild: true,
                                keepAll: true,
                                reportDir: 'playwright-report',
                                reportFiles: 'index.html',
                                reportName: "Playwright Local E2E Report"
                            ])
                        }
                    } 
                }
            }
        }

        stage('Deploy Staging') {
            agent {
                docker {
                image 'node:18-alpine'
                reuseNode true
                }
            }
            steps {
                sh '''
                    npm install netlify-cli@20.1.1 node-jq
                    node_modules/.bin/netlify --version
                    echo "Deploying to Netlify SiteID: ${NETLIFY_SITE_ID}"
                    node_modules/.bin/netlify status 
                    node_modules/.bin/netlify deploy --dir=build --json > deploy.output.json
                    node_modules/.bin/node-jq -r 'deploy_url' deploy.output.json
                    echo "Deployed to Netlify SiteID: ${NETLIFY_SITE_ID}"
                '''
                script {
                env.STAGING_URL = sh(script: "node_modules/.bin/node-jq -r 'deploy_url' deploy.output.json", returnStdout: true)
                }
            }
        }


        stage('Staging E2E') {
            agent {
                docker {
                image 'mcr.microsoft.com/playwright:v1.63.0-noble'
                reuseNode true

                }
            }

            environment {
                CI_ENVIRONMENT_URL = "${env.STAGING_URL}"
            }

            steps {
                sh '''
                CI=true npx playwright test --reporter=html
                '''
            }
            post {
                always {
                    publishHTML(target: [
                        allowMissing: false,
                        alwaysLinkToLastBuild: true,
                        keepAll: true,
                        reportDir: 'playwright-report',
                        reportFiles: 'index.html',
                        reportName: "Playwright Staging E2E Report"
                    ])
                }
            } 
        }

        stage('Approval') {
            steps {
                timeout(time: 15, unit: 'MINUTES') {
                    input message: 'Approve deployment to production?', ok: 'Deploy to PRODUCTION'
                }
            }
        }

        stage('Deploy PROD') {
            
            agent {
                docker {
                image 'node:18-alpine'
                reuseNode true
                }
            }
            steps {
                sh '''
                    npm install netlify-cli@20.1.1
                    node_modules/.bin/netlify --version
                    echo "Deploying to Netlify SiteID: ${NETLIFY_SITE_ID}"
                    node_modules/.bin/netlify status 
                    node_modules/.bin/netlify deploy --dir=build --prod
                    echo "Deployed to Netlify SiteID: ${NETLIFY_SITE_ID}"
                '''
            }
            
            post {
                always {
                    script {
                        // Consultamos la API oficial de Netlify para ver el estado real del sitio en producción
                        def status = sh(
                            script: '''
                                curl -s -H "Authorization: Bearer $NETLIFY_AUTH_TOKEN" \
                                "https://api.netlify.com/api/v1/sites/$NETLIFY_SITE_ID/deploys?production=true&per_page=1" \
                                | grep -o '"state":"[^"]*"' | head -n 1
                            ''',
                            returnStdout: true
                        ).trim()

                        echo "Estado real en Netlify Producción: ${status ?: 'No se pudo consultar'}"
                    }
                }
            }
        }


        stage('Production E2E') {
            agent {
                docker {
                image 'mcr.microsoft.com/playwright:v1.63.0-noble'
                reuseNode true

                }
            }

            environment {
                CI_ENVIRONMENT_URL = 'https://tangerine-lily-23d6b1.netlify.app'
            }

            steps {
                sh '''
                CI=true npx playwright test --reporter=html
                '''
            }
            post {
                always {
                    publishHTML(target: [
                        allowMissing: false,
                        alwaysLinkToLastBuild: true,
                        keepAll: true,
                        reportDir: 'playwright-report',
                        reportFiles: 'index.html',
                        reportName: "Playwright Production E2E Report"
                    ])
                }
            } 
        }
    }
}

