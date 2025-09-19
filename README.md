# student-management-system
# 学生管理系统 (Student Management System)

一个使用 Java 编写的控制台应用程序，实现了完整的用户登录验证和学生信息管理功能。

## 功能特点

- **用户认证系统**: 用户注册、登录、忘记密码（包含验证码校验）
- **学生信息管理**: 对学生信息进行增删改查 (CRUD) 操作
- **数据校验**: 对用户名、密码、身份证号、手机号进行了格式校验

## 技术栈

- Java
- ArrayList (用于数据存储)

## 如何运行

1.  克隆本项目到本地。
2.  使用 IDE（如 IntelliJ IDEA）打开项目。
3.  直接运行 `main1.java` 文件即可启动程序。

## 项目结构

- `main1.java` -> 主程序入口，包含菜单和主要逻辑
- `Secret.java` -> 用户实体类，包含用户信息和认证方法
- `Student.java` -> 学生实体类
