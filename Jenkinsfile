pipeline {

    agent any


    environment {

        AWS_REGION = "ap-south-1"

        ECR_REGISTRY = "250293963689.dkr.ecr.ap-south-1.amazonaws.com"

        IMAGE_NAME = "feature-springboot-app"

        IMAGE_TAG = "${BUILD_NUMBER}"

        CD_REPO = "https://github.com/danesh854/spingboot-cd-pipeline.git"

        JAVA8_HOME = "/usr/lib/jvm/java-8-openjdk-amd64"

    }



    stages {



        stage('Checkout') {

            steps {

                git branch: 'main',
                url: 'https://github.com/danesh854/springboot-build-pipeline.git'

            }

        }




        stage('Stage I: Build Jar') {

            steps {

                echo "Building SpringBoot Application using Java8"

                sh """

                export JAVA_HOME=$JAVA8_HOME

                export PATH=$JAVA_HOME/bin:$PATH

                java -version

                mvn clean package

                """

            }

        }





        stage('Stage II: Code Coverage') {

            steps {

                echo "Running Jacoco Report"

                sh """

                export JAVA_HOME=$JAVA8_HOME

                export PATH=$JAVA_HOME/bin:$PATH

                mvn jacoco:report

                """

            }

        }





        stage('Stage III: SCA Scan') {

            steps {

                echo "Running OWASP Dependency Check"

                sh """

                export JAVA_HOME=$JAVA8_HOME

                export PATH=$JAVA_HOME/bin:$PATH

                mvn org.owasp:dependency-check-maven:check

                """

            }

        }






        stage('Stage IV: SonarQube SAST') {

            steps {

                echo "Running Sonar Analysis"


                withSonarQubeEnv('mysonarqube') {


                    sh """

                    export JAVA_HOME=$JAVA8_HOME

                    export PATH=$JAVA_HOME/bin:$PATH


                    mvn sonar:sonar \
                    -Dsonar.coverage.jacoco.xmlReportPaths=target/site/jacoco/jacoco.xml \
                    -Dsonar.dependencyCheck.jsonReportPath=target/dependency-check-report.json \
                    -Dsonar.dependencyCheck.htmlReportPath=target/dependency-check-report.html \
                    -Dsonar.projectName=springboot-app

                    """

                }

            }

        }






        stage('Stage V: Quality Gate') {

            steps {

                echo "Checking Sonar Quality Gate"


                script {


                    timeout(time: 2, unit: 'MINUTES') {


                        def qg = waitForQualityGate()


                        if (qg.status != 'OK') {


                            error "Quality Gate Failed : ${qg.status}"


                        }

                    }

                }

            }

        }








        stage('Stage VI: Docker Build') {

            steps {

                echo "Building Docker Image"


                sh """

                docker build \
                -t $ECR_REGISTRY/$IMAGE_NAME:$IMAGE_TAG .

                """

            }

        }









        stage('Stage VII: Push Image To ECR') {


            steps {


                echo "Pushing Docker Image To AWS ECR"


                sh """

                aws ecr get-login-password \
                --region $AWS_REGION \
                | docker login \
                --username AWS \
                --password-stdin $ECR_REGISTRY



                docker push \
                $ECR_REGISTRY/$IMAGE_NAME:$IMAGE_TAG


                """

            }

        }









        stage('Stage VIII: Trivy Scan') {


            steps {


                echo "Scanning Docker Image"


                sh """

                trivy image \
                --scanners vuln \
                $ECR_REGISTRY/$IMAGE_NAME:$IMAGE_TAG \
                > trivyresults.txt || true


                """

            }


        }










        stage('Stage IX: Smoke Test') {


            steps {


                echo "Testing Docker Container"


                sh """

                docker rm -f smokerun || true


                docker run -d \
                --name smokerun \
                -p 8080:8080 \
                $ECR_REGISTRY/$IMAGE_NAME:$IMAGE_TAG



                sleep 60


                ./check.sh


                docker rm -f smokerun


                """

            }

        }









        stage('Stage X: Update GitOps Repository') {


            steps {


                echo "Updating Kubernetes Deployment Image Tag"



                withCredentials([usernamePassword(
                    
                    credentialsId: 'github-token',
                    
                    usernameVariable: 'GIT_USER',
                    
                    passwordVariable: 'GIT_TOKEN'
                
                )]) {



                sh """

                cd /tmp


                rm -rf spingboot-cd-pipeline



                git clone https://${GIT_USER}:${GIT_TOKEN}@github.com/danesh854/spingboot-cd-pipeline.git



                cd spingboot-cd-pipeline





                sed -i \
                "s|image: .*|image: $ECR_REGISTRY/$IMAGE_NAME:$IMAGE_TAG|g" \
                kubernetes/deployment.yml






                git config user.email "jenkins@example.com"

                git config user.name "jenkins"




                git add kubernetes/deployment.yml



                git commit \
                -m "Updated image tag $IMAGE_TAG" || true



                git push origin main


                """

                }


            }

        }



    }






    post {


        success {

            echo "SUCCESS: Image pushed to ECR and GitOps updated. ArgoCD deploying..."

        }


        failure {

            echo "Pipeline Failed"

        }


    }


}
