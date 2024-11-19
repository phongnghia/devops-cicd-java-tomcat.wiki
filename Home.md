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

