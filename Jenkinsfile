pipeline{
    agent any

    stages{
        stage('Instalação das dependencias') {
            steps{
                bat "npm install"
            }
        }

        stage('Execução dos testes') {
            parallel{
                stage('Testes da suite 1'){
                    steps{
                        bat "npm run teste-suite-1 "
                    }
                }

                stage('Testes da suite 2'){
                    steps{
                        bat "npm run teste-suite-2 "
                    }
                }

                 stage('Testes da suite 3'){
                    steps{
                        bat "npm run teste-suite-3 "
                    }
                }



            }
        }
    }

    post{
       success{
          echo 'Build e testes executados com sucesso '
       } 
       failure{
          echo 'Falha na execução do pipeline'
       }
    }





}