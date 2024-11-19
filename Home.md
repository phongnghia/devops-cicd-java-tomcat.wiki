# Tài liệu mô tả quy trình triển khai ứng dụng
## 1. Tổng quan
Tên ứng dụng: [devops-cicd-java-tomcat](https://github.com/phongnghia/devops-cicd-java-tomcat)

Mục đích: Mô tả chi tiết các bước cần thiết để triển khai ứng dụng

Công nghệ sử dụng:

Ngôn ngữ: Python, Java

Hạ tầng: AWS CDK, EC2, S3, CodePipeline, CodeBuild

## 3. Chuẩn bị môi trường
### Thiết lập môi trường

Tạo virtualenv:

`python -m venv .venv`

Cài đặt AWS CDK, AWS CLI, Java, JDK, Maven

## Quy trình triển khai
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

