pipeline{
    agent any
    stages{
        stage("test"){
            when{
                changeset "p1"
            }
            steps{
                echo "its testing stage"
                sh("uptime")
            }
        }
        stage("dev"){
            when{
                changeset "p1"
            }
            steps{
                echo "its developmet stage"
                sh("uname")
            }
        }
    }
    post{
        always{
            echo "it can failure or sucess for job $JOB_NAME its build numbet is $BUILD_NUMBER"
        }
        failure{
            echo "its will run only during faulure "
        }
        success{
            echo "it wil only during sucess"
            sh("free")
            sh("git diff HEAD~1 HEAD")
        }
    }
    
}
