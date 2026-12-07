
pipeline {

    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Downloading source code from GitHub'
            }
        }

        stage('Build') {
            steps {
                echo 'Starting application build'

                bat '''
                if not exist index.html exit /b 1
                if not exist style.css exit /b 1
                if not exist script.js exit /b 1

                echo All application files are available
                '''
            }
        }

        stage('Test') {
            steps {
                echo 'Testing application files'

                bat '''
                powershell -NoProfile -ExecutionPolicy Bypass -Command "$files = @('index.html','style.css','script.js'); foreach ($file in $files) { if (!(Test-Path $file)) { Write-Error ('Missing file: ' + $file); exit 1 }; if ((Get-Item $file).Length -eq 0) { Write-Error ('Empty file: ' + $file); exit 1 } }; Write-Host 'All three application files passed testing'"
            }
        }

        stage('Package') {
            steps {
                echo 'Creating ZIP package'

                bat '''
                if exist railway-reservation.zip del railway-reservation.zip

                powershell -NoProfile -ExecutionPolicy Bypass -Command "Compress-Archive -Path index.html,style.css,script.js -DestinationPath railway-reservation.zip -Force"

                if not exist railway-reservation.zip exit /b 1

                echo ZIP package created successfully
                '''
            }
        }
    }

    post {
        success {
            echo 'Railway Reservation Build Successful!'
        }

        failure {
            echo 'Railway Reservation Build Failed!'
        }
    }
}
