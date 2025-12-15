pipeline
{
    agent any
    stages
    {
        stage('contionous download')
        {
            steps
            {
                git 'https://github.com/IntelliqDevops/maven.git'
            }
        }
        stage('continous build')
        {
            steps
            {
                sh 'mvn package'
            }
        }
        stage('continous deployment')
        {
            steps
            {
                deploy adapters: [tomcat9(alternativeDeploymentContext: '', credentialsId: '53e87ba8-d535-428f-9e2e-2b1dc2f307a9', path: '', url: 'http://172.31.27.205:8080')], contextPath: 'mytestapp', war: '**/*.war'
            }
        }
        stage('continous testing')
        {
            steps
            {
                git 'https://github.com/IntelliqDevops/FunctionalTesting.git'
                sh 'java -jar /var/lib/jenkins/workspace/declarative/testing.jar'
            }
        }
        stage('continous delivery')
        {
            steps
            {
                deploy adapters: [tomcat9(alternativeDeploymentContext: '', credentialsId: '53e87ba8-d535-428f-9e2e-2b1dc2f307a9', path: '', url: 'http://172.31.23.105:8080')], contextPath: 'myprodapp', war: '**/*.war'
            }
        }
    }
}
