pipeline{
    agent any
    stages{
        stage("test"){
            when{
                changeset "website.yaml"
            }
            steps{
                echo "Installing pip in stage1"
                sh("sudo yum install python3-pip* -y")
            }
        }
        stage("dev"){
            when{
                changeset "website.yaml"
            }
            steps{
                echo "Coforing pip is installed"
                sh("sudo pip --version")
            }
        }
        stage("prd"){
            when{
                changeset "website.yaml"
            }
            steps{
                echo "Now we are installing ansible"
                sh("sudo pip3 install ansible")
                sh("sudo ansible --version")
            }
        }
        stage("final stage"){
            when{
                changeset "website.yaml"
            }
            steps{
                sh("sudo cp $WORKSPACE/website.yaml /tmp")
                sh ("sudo ansible-playbook /tmp/website.yaml")
            }
        }
        
    }
}
