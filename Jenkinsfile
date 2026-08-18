pipeline {
    agent any

    environment {
        DEPLOY_DIR = 'D:\\jenkins_site\\'
    }

    stages {

        stage('Checkout') {
            steps {
                echo '--- Stage 1: Checkout ---'
                git branch: 'main', url: 'https://github.com/Vaishanavi-13/Exp6_Devops.git'
                echo 'Repository checked out successfully.'
            }
        }

        stage('Validate') {
            steps {
                echo '--- Stage 2: Validate ---'
                bat '''
                    IF NOT EXIST trial.txt (
                        echo ERROR: trial.txt not found!
                        exit /b 1
                    ) ELSE (
                        echo trial.txt found.
                    )

                    IF NOT EXIST Jenkinsfile (
                        echo ERROR: Jenkinsfile not found!
                        exit /b 1
                    ) ELSE (
                        echo Jenkinsfile found.
                    )

                    echo Validation passed successfully.
                '''
            }
        }

        stage('Deploy') {
            steps {
                echo '--- Stage 3: Deploy ---'
                bat '''
                    IF NOT EXIST D:\\jenkins_site (
                        mkdir D:\\jenkins_site
                        echo Created deployment directory C:\\jenkins_site
                    )
                    xcopy /E /I /Y "%WORKSPACE%\\*" "C:\\jenkins_site\\"
                    echo Deployment to D:\\jenkins_site completed successfully.
                '''
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully! Site deployed to D:\\jenkins_site\\'
        }
        failure {
            echo 'Pipeline FAILED. Please check the logs above.'
        }
    }
}