# Tài liệu mô tả quy trình triển khai ứng dụng
## 1. Tổng quan
> Tên ứng dụng: [devops-cicd-java-tomcat](https://github.com/phongnghia/devops-cicd-java-tomcat)
> Mục đích: Mô tả chi tiết các bước cần thiết để triển khai ứng dụng
> Công nghệ sử dụng:
> Ngôn ngữ: Python, Java
> Hạ tầng: AWS CDK, EC2, S3, CodePipeline, CodeBuild

## 3. Chuẩn bị môi trường
### Thiết lập môi trường
> Tạo virtualenv:
> `python -m venv .venv`
> Cài đặt AWS CDK, AWS CLI, Java, JDK, Maven