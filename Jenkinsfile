pipeline {

    agent { label 'build' }


    environment {

        AWS_REGION = "ap-south-1"

        ECR_REGISTRY = "250293963689.dkr.ecr.ap-south-1.amazonaws.com"

        IMAGE_NAME = "feature-springboot-app"

        IMAGE_TAG = "${BUILD_NUMBER}"

    }


    stages {


        stage('Checkout') {

            steps {

                git branch: 'main',
                url: 'https://github.com/danesh854/springboot-build-pipeline.git'

            }

        }



        stage('Stage I: Build') {

            steps {

                echo "Building Jar Component..."

                sh """
                export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64
                mvn clean package
                """

            }

        }




        stage('Stage II: Code Coverage') {

            steps {

                echo "Running Jacoco Code Coverage..."

                sh """
                export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64
                mvn jacoco:report
                """

            }

        }




        stage('Stage III: SCA') {

            steps {

                echo "Running OWASP Dependency Check..."

                sh """
                export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64
                mvn org.owasp:dependency-check-maven:check
                """

            }

        }




        stage('Stage IV: SAST') {

            steps {

                echo "Running SonarQube Scan..."

                withSonarQubeEnv('mysonarqube') {


                    sh """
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

                echo "Checking Quality Gate..."

                script {


                    timeout(time: 1, unit: 'MINUTES') {


                        def qg = waitForQualityGate()


                        if (qg.status != 'OK') {


                            error "Pipeline failed because of Quality Gate: ${qg.status}"


                        }

                    }

                }

            }

        }






        stage('Stage VI: Build Docker Image') {

            steps {


                echo "Building Docker Image..."


                sh """

                docker build \
                -t $ECR_REGISTRY/$IMAGE_NAME:$IMAGE_TAG .

                """

            }

        }





        stage('Stage VII: Push Image To AWS ECR') {


            steps {


                echo "Pushing Image to ECR..."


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






        stage('Stage VIII: Trivy Image Scan') {


            steps {


                echo "Scanning Docker Image..."


                sh """

                trivy image \
                --scanners vuln \
                $ECR_REGISTRY/$IMAGE_NAME:$IMAGE_TAG \
                > trivyresults.txt


                """

            }

        }






        stage('Stage IX: Smoke Test') {


            steps {


                echo "Running Container Smoke Test..."


                sh """

                docker run -d \
                --name smokerun \
                -p 8080:8080 \
                $ECR_REGISTRY/$IMAGE_NAME:$IMAGE_TAG


                sleep 90


                ./check.sh


                docker rm --force smokerun


                """

            }

        }






        stage('Stage X: Update GitOps Repository') {


            steps {


                echo "Updating Kubernetes Manifest..."


                sh """

                cd /tmp


                rm -rf spingboot-cd-pipeline



                git clone \
                https://github.com/danesh854/spingboot-cd-pipeline.git



                cd spingboot-cd-pipeline



                sed -i \
                "s|feature-springboot-app:.*|feature-springboot-app:${BUILD_NUMBER}|g" \
                kubernetes/deployment.yml



                git add .



                git commit \
                -m "Updated image tag to ${BUILD_NUMBER}"



                git push origin main


                """

            }


        }



    }



    post {


        success {


            echo "CI Pipeline Completed Successfully. ArgoCD will deploy automatically."


        }


        failure {


            echo "Pipeline Failed. Check Jenkins logs."


        }


    }


}
