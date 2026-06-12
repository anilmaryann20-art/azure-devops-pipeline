@Library('shared-lib') _
    
    pipeline {
        agent any

        parameters{
            choice(
                name:'DEPLOY_ENV',
                choices:['dev','staging','production'],
                description:'Select an env'
            )
            string(
                name:'APP_VERSION',
                defaultValue:'1.0.0',
                description:'Application Version'

            )
            booleanParam(
                name:'RUN_TESTS',
                defaultValue:true,
                description:'Run autoated tests?'

            )

        }
        environment{
            APP_NAME = 'devops-prep'
        }
        stages{
            stage('Source'){
                steps{
                    echo "Pipeline #${env.BUILD_NUMBER} started"
                    echo "Version: ${params.APP_VERSION} --> ${params.DEPLOY_ENV}"
                }
            }

            stage('Build'){
                steps{
                    echo "Building ${env.APP_NAME} v${params.APP_VERSION}"
                    bat 'echo Build complete'
                }
            }

            stage('Test'){
                when{
                    expression {params.RUN_TESTS}

                }
                parallel {
                    stage('Unit Tests') {
                        steps {
                            runTests()
                        }
                     }

                    stage('Integration Tests') {
                        steps {
                            bat 'echo Running integration tests'
                        }
                    }

                }
            }
            
            stage('Security Scan'){
                steps{
                    securityScan()
                    exit 1
                }
            }
            stage('Deploy'){
                steps{
                    deployToEnvironment(params.Deploy_ENV)
                    
                }
            }
        }

        post{
            success{
                echo "Pipleine finished successfully"
            }
            failure{
                echo "Pipleline failed"
            }
            always{
                echo "Build finished"
            }
        }

    }
