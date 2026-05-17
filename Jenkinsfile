pipeline {
    agent any
    
    triggers {
        // This works together with webhook
        githubPush()
    }
    
    stages {
        stage('Checkout / Pull Code') {
            steps {
                echo '🔄 Pulling latest code from develop branch...'
                
                // Method 1: Using checkout scm (Recommended)
                checkout scm
                
                // Method 2: Manual git clone/pull to specific folder
                dir('source-code') {  // ← Pulls into 'source-code' folder
                    git branch: 'develop',
                        url: 'https://github.com/yourusername/your-repo.git',
                        credentialsId: 'your-git-credentials-id'  // Optional
                }
                
                // Show files after pull
                sh 'ls -la'
                sh 'pwd'
            }
        }
        
        stage('Verify') {
            steps {
                echo '✅ Code successfully pulled!'
                sh 'ls -R source-code'  // List files in the folder
            }
        }
    }
    
    post {
        success {
            echo '🎉 Pipeline executed successfully!'
        }
        failure {
            echo '❌ Pipeline failed!'
        }
    }
}
