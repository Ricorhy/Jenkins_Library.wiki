# **How to setup Global Pipeline Libraries:**

* Global Pipeline Libraries exists only in the newer versions of Jenkins (ADOP Jenkins not updated)
* Go to Jenkins Home Page and select Manage Jenkins > Configure System > Global Pipeline Libraries
![](https://1drv.ms/u/s!AneLEKFPW0cYgyFnyyjaSgnvB5zj?e=9y2dcz)
* Use methods in pipeline syntax as shown from sample below

**Note: Make sure method calls are within stages**

### Sample Pipeline Code:

`@Library('my-shared-lib')_ //Declaration of Custom Library

def mvnTool = 'M3'

def branch = '*/master'
def sourceCodeRepo = 'https://gitlab.com/erwinmeer/my-simple-java'

def scmUserCreds = 'gitlab-user'

def dockerRegistry = 'erwinmeer/java-sample'
def dockerCreds = 'dockerhub'

node {
    
    stage('Checkout SCM'){
        checkoutRepo{
            gitUrl = "${sourceCodeRepo}"
            credentials = "${scmUserCreds}"
            branch = "${branch}"
        }
    }
    
    stage('Build'){
        // FROM SHARED LIB: SET PATH OF MVN
        setJavaTool {
            tool = "${mvnTool}"
        }
        sh "mvn clean install"
    }
    
    stage('Test') {
        sh "mvn test"
    }
    
    stage('Build Dockerfile and Push to registry'){
        
        // FROM SHARED LIBRARY: BUILD AND PUBLISH DOCKER IMAGE TO DOCKERHUB
        dockerBuildAndPublish{
            registry = "${dockerRegistry}"
            dockerCredentials = "${dockerCreds}"
        }
    }
    
    stage('Deploy to Test'){
        echo "Running container"
    }
}`