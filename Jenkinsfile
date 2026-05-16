pipeline {
    agent any
    
    tools {
        jdk 'JDK'
        maven 'Maven'
    }
    
    parameters { 
        choice(name: 'CHOICES', choices: ['Git', 'Maven', 'Files'], description: 'Pick something') 
    }
    
    stages {
        stage('Checkout') {
            steps {
                checkout scmGit(branches: [[name: '*/master']], extensions: [], userRemoteConfigs: [[url: 'https://github.com/opstree/spring3hibernate.git']])
            }
        }
        
        // This wrapper stage was missing in your code
        stage('Parallel Execution Block') {
            parallel {
                stage('GitLeaks Scan') {
                    steps {
                        catchError(buildResult: 'SUCCESS', stageResult: 'SUCCESS') {
                            sh 'gitleaks detect --source=. --report-format=json --report-path=gitleaks-report.json'
                        }
                    }
                }

                stage('Maven Workflow') {
                    stages {
                        stage('Approval') {
                            steps {
                                input message: 'Do you want to proceed with the Maven build?'
                            }
                        }

                        stage('Patch Pom.xml') {
                            steps {
                                sh "sed -i 's/<source>1.6<\\/source>/<source>1.8<\\/source>/g; s/<target>1.6<\\/target>/<target>1.8<\\/target>/g' pom.xml"
                            }
                        }

                        stage('Compile') {
                            steps {
                                sh 'mvn clean compile'
                            }
                        }

                        stage('Maven Test') {
                            when { 
                                expression { params.CHOICES == 'Maven' }
                            }
                            steps {
                                sh 'mvn test -DargLine="--add-opens java.base/java.lang=ALL-UNNAMED"'
                            }
                        }
                    }
                } 
            }
        } 
    } // End of global stages
    
    post {
        always {
            archiveArtifacts artifacts: 'gitleaks-report.json', allowEmptyArchive: true
        }
    }
}
