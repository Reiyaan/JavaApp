pipeline {
  agent any
  
   tools {
   
   maven 'Maven'
   
  }
  
  stages {
  
    stage('checkpoint') {
      
       steps {
       
          git branch: 'main' , url: 'https://github.com/Reiyaan/JavaApp.git'
          
          }
       }
       
       
    stage('test') {
    
      steps {
      
        sh 'mvn clean install'
        
        
     }
   }
   
   
   stage('run') {
   
     steps {
     
       sh 'mvn exec:java -Dexec.mainClass=com.example.App'
       
     }
   }
  }
}   
