# Tài liệu mô tả quy trình triển khai ứng dụng
## 1. Tổng quan
Tên ứng dụng: [devops-cicd-java-tomcat](https://github.com/phongnghia/devops-cicd-java-tomcat)

Mục đích: Mô tả chi tiết các bước cần thiết để triển khai ứng dụng

Công nghệ sử dụng:

Ngôn ngữ: Python, Java

Hạ tầng: AWS CDK, EC2, S3, CodePipeline, CodeBuild

## 2. Chuẩn bị môi trường
### Thiết lập môi trường

Tạo virtualenv:

`python -m venv .venv`

Cài đặt AWS CDK, AWS CLI, Java, JDK, Maven

## 3. Quy trình triển khai
### Khởi tạo AWS CDK app

`cdk init app --language python

### Chạy virtualenv

`source.bat`

### Cài đặt requirement packages

`pip install -r requirement-dev.txt`

`pip install -r requirement.txt`

_Cài đặt các library cần thiết cho app_
> aws-cdk.core
> aws-cdk.aws-ec2
> aws-cdk.aws-elasticloadbalancingv2
> aws-cdk.aws-autoscaling
> aws-cdk.aws-codepipeline
> aws-cdk.aws-codepipeline-actions
> aws-cdk.aws-codebuild
> aws-cdk.aws-iam
> cdk-nag

### Khởi tạo stack devops_cicd_java_tomcat/devops_cicd_java_tomcat_stack.py

    class DevopsCicdJavaTomcatStack(Stack):
        def __init__(self, scope: Construct, id: str, environment: str = None, **kwargs) -> None:
        super().__init__(scope, id, **kwargs)`


### khởi tạo parameters.yaml để lưu thông tin cấu hình EC2 cho 3 môi trường dev, test, prod
    dev:
        instance_type: t2.micro
        min_size: 1
        max_size: 2
    test:
        instance_type: t2.micro
        min_size: 2
        max_size: 4
    prod:
        instance_type: t2.micro
        min_size: 3
        max_size: 6
    default:
        instance_type: t2.micro
        min_size: 1
        max_size: 2

### Khởi tạo ứng dụng Java Tomcat example API

### Khởi tạo buildspec.yml cho việc build ứng dụng Java Tomcat và Run testcase

_java_tomcat_application/buildspec.yml_

    version: 0.2

    phases:
      install:
        runtime-versions:
          java: corretto17
      build:
        commands:
          - echo "BUILD JAVA TOMCAT APPLICATION"
          - echo Build started on `date`
          - cd java_tomcat_application
          - mvn clean package  # Assuming you are using Maven to build your WAR file
    artifacts:
      files:
        - "*.war"
      base-directory: 'java_tomcat_application/target'

_tests/buildspec.yml_

    version: 0.2

    env:
      variables:
        JAVA_HOME: "/usr/lib/jvm/java-17-openjdk-amd64"
        CATALINA_HOME: "/usr/share/tomcat9"
        CATALINA_BASE: "/var/lib/tomcat9"
        CATALINA_TMPDI: /tmp
        JAVA_OPTS: "-Djava.awt.headless=true"

    phases:
      install:
        commands:
          - sudo apt update -y
          - echo Installing Tomcat 9.0.86
          - sudo apt install tomcat9 openjdk-17-jdk -y
          - cd java_tomcat_application
          - mvn clean package; cd ..
          - sudo mkdir -p /var/lib/tomcat9/webapps/
          - sudo chmod -R 755 /var/lib/tomcat9/webapps/
          - sudo chown -R tomcat:tomcat /var/lib/tomcat9/webapps/
          - cp java_tomcat_application/target/java-tomcat-application-1.0-SNAPSHOT.war /var/lib/tomcat9/webapps/java-tomcat-application.war
          - cat /lib/systemd/system/tomcat9.service
          - ls /usr/libexec/tomcat9
          - ls /usr/lib/jvm/
          - export PATH=$JAVA_HOME/bin:$PATH
          - sudo -E /usr/libexec/tomcat9/tomcat-update-policy.sh
          - nohup sudo -E /usr/libexec/tomcat9/tomcat-start.sh > tomcat.log 2>&1 &
          - cat tomcat.log
  
      build:
        commands:
          - echo Installing dependencies
          - curl -O https://bootstrap.pypa.io/get-pip.py
          - python3 get-pip.py
          - pip install requests
          - echo Running API tests
          - cd tests
          - python test_api.py

    artifacts:
      files: ["**/*"]

### Khởi tạo test_api để kiểm tra ứng dụng Java tomcat được triển khai và work

    import os
    import requests

    EC2_PUBLIC_IP="localhost" #"54.255.175.204"

    def test_api():
        url = "http://%s:8080/java-tomcat-application/api/hello" % EC2_PUBLIC_IP
        response = requests.get(url)
        assert response.status_code == 200, f"API Test Failed: {response.status_code}"
        print("API Test Passed!")

    if __name__ == "__main__":
        test_api()

## 4. Các bước triển khai ứng dụng AWS CDK lên môi trường AWS

### Tạo secret cho github token trên AWS Secrets Manager

![Github-token](https://github.com/phongnghia/packages/blob/master/Add-github-token.png)

### Chạy aws configure để login

`aws configure`

### Chạy cdk bootstrap để chuẩn bị resource trên AWS

_Thêm các biến env để thực hiện chạy cdk bootstrap_

`set CDK_DEFAULT_ACCOUNT="<ACCOUNT_ID>"`

`set CDK_DEFAULT_REGION="<REGION>"`

`cdk bootstrap`

### Chạy cdk synth để chuyển đổi code CDK thành các templates CloudFormation

`cdk synth`

### Để triển khai ứng dụng AWS CDK cho 3 môi trường dev, test, prod. Tạo các stage cho cả 3 môi trường

_Sử dụng command cdk deploy để triển khai ứng dụng_

`cdk deploy --all`

    #!/usr/bin/env python3
    import os

    from aws_cdk import App

    from devops_cicd_java_tomcat.devops_cicd_java_tomcat_stack import DevopsCicdJavaTomcatStack

    app = App()
    # Dev
    DevopsCicdJavaTomcatStack(app, "DevopsCicdJavaTomcatStack-Dev", environment="dev", env={"account": os.getenv('CDK_DEFAULT_ACCOUNT'), "region": os.getenv('CDK_DEFAULT_REGION')})
    # Test
    DevopsCicdJavaTomcatStack(app, "DevopsCicdJavaTomcatStack-Test", environment="test", env={"account": os.getenv('CDK_DEFAULT_ACCOUNT'), "region": os.getenv('CDK_DEFAULT_REGION')})
    # Production
    DevopsCicdJavaTomcatStack(app, "DevopsCicdJavaTomcatStack-Prod", environment="prod", env={"account": os.getenv('CDK_DEFAULT_ACCOUNT'), "region": os.getenv('CDK_DEFAULT_REGION')})

    app.synth()

![CDK-Deploy](https://github.com/phongnghia/packages/blob/master/cdk-deploy.png)

## 5. Các hình ảnh demo cho việc triển khai ứng dụng lên AWS

### CloudFormation

![CloudFormation](https://github.com/phongnghia/packages/blob/master/cloudFormation.png)

### S3 Bucket

![S3-Bucket](https://github.com/phongnghia/packages/blob/master/S3-Bucket.png)

### CodePipeline

![CodePipeline](https://github.com/phongnghia/packages/blob/master/codePipeline.png)

### CodeBuild

![CodeBuild](https://github.com/phongnghia/packages/blob/master/codeBuild.png)

### Stages trong pipeline

![Stages](https://github.com/phongnghia/packages/blob/master/Stages.png)

### Test stage để run testcase đảm bảo ứng dụng Java tomcat hoạt động tốt

![TestStage](https://github.com/phongnghia/packages/blob/master/Test-stage.png)

### EC2 Instance, Security group và Load balancer được khởi tạo từ CodePipeline

![EC2-Instance](https://github.com/phongnghia/packages/blob/master/EC2-Instance.png)

![Security-group](https://github.com/phongnghia/packages/blob/master/SG.png)

![Load-balancer](https://github.com/phongnghia/packages/blob/master/LB.png)