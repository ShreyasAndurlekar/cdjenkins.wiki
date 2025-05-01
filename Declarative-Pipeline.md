<pre>pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch:'xampp', url:'https://github.com/ShreyasAndurlekar/cdjenkins.git'
            }
        }

        stage('Deploy to XAMPP') {
            steps {
                bat 'xcopy /Y /I *.html D:\\xampp\\htdocs\\'
            }
        }

        stage('Start Apache') {
            steps {
                bat 'D:\\xampp\\apache\\bin\\httpd.exe -k start'
            }
        }
    }
}
</pre>