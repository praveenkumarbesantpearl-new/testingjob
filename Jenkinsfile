pipeline{
    agent any
    stages{
        stage("test"){
            steps{
                sh("uptime")
                sh("uname -r")
            }
        }
        stage("dev"){
            steps{
                sh("uname")
            }
        }
    }
    post{
        always{
            echo "Need to verify its success or not"
        }
        failure{
            echo "job $JOB_NAME with $BUILD_NUMBER is failed"
        }
        success{
            echo "job $JOB_NAME with $BUILD_NUMBER is success"
            sh("free")
        }
    }
}
