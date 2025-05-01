<pre>
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                 git branch: 'java', url:'https://github.com/ShreyasAndurlekar/cdjenkins.git'
            }
        }

        stage('Compile') {
            steps {
                script {
                        bat 'javac Addition.java'
                }
            }
        }

        stage('Run') {
            steps {
                script {
                    bat 'java Addition'
                    
                }
            }
        }
    }
}</pre>

