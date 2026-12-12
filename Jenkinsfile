pipeline{
    agent any
    stages{
        stage("test"){
            when{
                changeset "mp.yaml"
            }
            steps{
                echo "Stage1"
                sh("sudo yum install python3-pip* -y")
            }
        }
        stage("dev"){
            when{
                changeset "mp.yaml"
            }
            steps{
                sh("sudo pip --version")
                sh("sudo pip3 install ansible")
            }
        }
        stage("prd"){
            when{
                changeset "mp.yaml"
            }
            steps{
                 sh("cp $WORKSPACE/mp.yaml /tmp")
                 sh ("ansible localhost -m shell -a 'uptime'")
                 sh("ansible-playbook /tmp/mp.yaml")
            }    
        }
    }
}
