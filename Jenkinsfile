pipeline {
    agent any
    
    triggers {
    pollSCM('H/2 * * * *')
    }

    options {
        skipDefaultCheckout(true)
    }

    environment {
        STAGING_DIR = 'C:/Jenkins/staging/Food-Delivery-App'
    }

    stages {
        stage('1. Checkout') {
            steps {
                checkout scm
            }
        }

        stage('2. Validation') {
            steps {
                powershell '''
                    $ErrorActionPreference = "Stop"

                    if (!(Test-Path "index.html")) {
                        throw "index.html missing"
                    }

                    $content = Get-Content "index.html" -Raw

                    if ($content -notmatch "Food Delivery Application" -or
                        $content -notmatch "Pizza" -or
                        $content -notmatch "Burger") {
                        throw "Validation failed"
                    }

                    Write-Host "Application validation successful"
                '''
            }
        }

        stage('3. Build and Package') {
            steps {
                powershell '''
                    $ErrorActionPreference = "Stop"
                    Compress-Archive -Path "index.html" -DestinationPath "food-delivery.zip" -Force
                    Write-Host "Application package created"
                '''

                archiveArtifacts artifacts: 'food-delivery.zip'
            }
        }

        stage('4. Deploy to Staging') {
            steps {
                powershell '''
                    $ErrorActionPreference = "Stop"

                    New-Item -ItemType Directory -Path $env:STAGING_DIR -Force | Out-Null

                    Expand-Archive -Path "food-delivery.zip" -DestinationPath $env:STAGING_DIR -Force

                    Write-Host "Deployment to staging successful"
                '''
            }
        }

        stage('5. Smoke Testing') {
            steps {
                powershell '''
                    $ErrorActionPreference = "Stop"
                    $app = Join-Path $env:STAGING_DIR "index.html"

                    if (!(Test-Path $app)) {
                        throw "Staging file missing"
                    }

                    $content = Get-Content $app -Raw

                    if ($content -notmatch "Food Delivery Application" -or
                        $content -notmatch "Pizza" -or
                        $content -notmatch "Burger") {
                        throw "Smoke test failed"
                    }

                    Write-Host "Staging smoke test passed"
                '''
            }
        }
    }

    post {
        success {
            echo 'Application deployed successfully!'
        }
        failure {
            echo 'Pipeline failed. Check Console Output.'
        }
    }
}
