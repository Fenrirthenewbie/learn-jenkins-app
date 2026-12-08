pipeline {
    agent any

    environment {
        NETLIFY_SITE_ID = '19f6c81a-6e5b-4274-883f-415621095e5d'
        NETLIFY_AUTH_TOKEN = credentials('Netlify-token')
        REACT_APP_VERSION = "1.0.${BUILD_ID}"
    }

    stages {
        
        stage('Build') {
            agent {
                docker {
                image 'node:20-alpine'
                reuseNode true
                }
            }
            steps {
                sh '''
                    node --version
                    npm --version
                    npm ci
                    echo "Jenkins checkout revision: ${GIT_COMMIT:-not-set}"
                    node_modules/.bin/playwright --version
                    npm ls @playwright/test playwright playwright-core
                    npm run build
                '''
                stash name: 'test-workspace',
                    includes: 'build/**,package.json,package-lock.json,src/**,public/**,e2e/**,playwright.config.js'
            }
        }
        
        stage('Tests') {
            parallel {
                stage('Unit Test'){
                    agent {
                        docker {
                        image 'mcr.microsoft.com/playwright:v1.64.1-noble'
                        reuseNode true
                        }
                    }
                    steps {
                        dir('unit-test') {
                            unstash 'test-workspace'
                            sh '''
                            npm ci
                            echo "test stage"
                            test -f build/index.html
                            npm test
                            '''
                        }
                    }
                    post {
                        always {
                            junit 'unit-test/jest-results/junit.xml'
                    }
                    }
                }
                stage('E2E') {
                    agent {
                        docker {
                        image 'mcr.microsoft.com/playwright:v1.64.1-noble'
                        reuseNode true

                        }
                    }
                    steps {
                        dir('e2e-test') {
                            unstash 'test-workspace'
                            sh '''
                            npm ci
                            node_modules/.bin/playwright --version
                            node -p "require('playwright/package.json').version"
                            npm ls @playwright/test playwright playwright-core
                            node_modules/.bin/serve -s build &
                            sleep 1
                            npx playwright test --reporter=html
                            '''
                        }
                    }
                    post {
                        always {
                            publishHTML(target: [
                                allowMissing: false,
                                alwaysLinkToLastBuild: true,
                                keepAll: true,
                                reportDir: 'e2e-test/playwright-report',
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
                image 'mcr.microsoft.com/playwright:v1.64.1-noble'
                reuseNode true

                }
            }

            environment {
                CI_ENVIRONMENT_URL = "to be set in shell script"
            }

            steps {
                sh '''
                npm install netlify-cli@20.1.1 node-jq
                node --version
                node_modules/.bin/netlify --version
                echo "Deploying to Netlify SiteID: ${NETLIFY_SITE_ID}"
                node_modules/.bin/netlify status 
                node_modules/.bin/netlify deploy --dir=build --json > deploy.output.json
                CI_ENVIRONMENT_URL=$(node_modules/.bin/node-jq -r '.deploy_url' deploy.output.json)
                echo "Deployed to Netlify SiteID: ${NETLIFY_SITE_ID}"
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


        stage('Deploy Production') {
            agent {
                docker {
                image 'mcr.microsoft.com/playwright:v1.64.1-noble'
                reuseNode true

                }
            }

            environment {
                CI_ENVIRONMENT_URL = 'https://tangerine-lily-23d6b1.netlify.app'
            }

            steps {
                sh '''
                node --version
                npx playwright test --reporter=html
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
                    publishHTML(target: [
                        allowMissing: false,
                        alwaysLinkToLastBuild: true,
                        keepAll: true,
                        reportDir: 'playwright-report',
                        reportFiles: 'index.html',
                        reportName: "Playwright Production E2E Report"
                    ])
                    script {
                        
                        def status = sh(
                            script: '''
                                curl -s -H "Authorization: Bearer $NETLIFY_AUTH_TOKEN" \
                                "https://api.netlify.com/api/v1/sites/$NETLIFY_SITE_ID/deploys?production=true&per_page=1" \
                                | grep -o '"state":"[^"]*"' | head -n 1
                            ''',
                            returnStdout: true
                        ).trim()

                        echo "Estado real en Netlify Producción: ${status}"
                    }
                }
            } 
        }
    }
}

