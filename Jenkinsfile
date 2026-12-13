pipeline{
    agent any
    stages{
        stage("test"){
            when{
                changeset "website.yaml"
            }
            steps{
                echo "Installing pip in stage1"
                sh("yum install python3-pip* -y")
            }
        }
        stage("dev"){
            when{
                changeset "website.yaml"
            }
            steps{
                echo "Coforing pip is installed"
                sh("pip --version")
            }
        }
        stage("prd"){
            when{
                changeset "website.yaml"
            }
            steps{
                echo "Now we are installing ansible"
                sh("pip3 install ansible")
                sh("ansible --version")
            }
        }
        stage("final stage"){
            when{
                changeset "website.yaml"
            }
            steps{
                sh("cp $WORKSPACE/website.yaml /tmp")
                sh ("ansible-playbook /tmp/website.yaml")
            }
        }
        
    }
}
