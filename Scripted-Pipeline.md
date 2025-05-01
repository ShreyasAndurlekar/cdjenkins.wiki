Make sure you install Apache as a background service

`cd xampp/apache/bin`


`httpd.exe -k install`

<pre>
node {
    stage('Checkout') {
        echo 'Cloning HTML files from GitHub...'
        git branch:'xampp', url:'https://github.com/ShreyasAndurlekar/cdjenkins.git'
    }

    stage('Deploy to XAMPP') {
        echo 'Deploying HTML files to XAMPP server...'
        bat 'xcopy /Y /I *.html "D:\\xampp\\htdocs\\"'
    }

    stage('Start Apache') {
       echo 'Starting Apache server...'
       bat 'D:\\xampp\\apache\\bin\\httpd.exe -k start'
    }

}</pre>
