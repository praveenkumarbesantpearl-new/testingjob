pipeline{
    agent any
    stages{
        stage("test"){
            when{
                not {
                   changeset "praveen"
                }    
            }
            steps{
                sh("uptime")
                error("stop build")
            }
        }
        stage("dev"){
            when{
                changeset "praveen"
            }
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
