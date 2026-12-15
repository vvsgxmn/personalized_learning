# 基于SpringBoot+Vue的个性化在线学习系统

![Spring Boot](https://img.shields.io/badge/-Spring%20Boot-6DB33F?style=flat-square&logo=spring-boot&logoColor=white) ![Vue3](https://img.shields.io/badge/-Vue3-grey?style=flat-square) ![MySQL](https://img.shields.io/badge/-MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![MyBatis](https://img.shields.io/badge/-MyBatis-000000?style=flat-square&logo=mybatis&logoColor=white) 

## 项目介绍

本系统是一款面向高校及职业教育场景的个性化在线学习管理平台，针对传统在线教学资源分散、学习进度难以量化跟踪、课后作业测验批改繁琐以及缺乏个性化辅导指引等痛点，将树形课程体系与章节学习、多媒体教学资源、在线作业与自动评分测验、学习计划跟踪、课程评论讨论以及 AI 智能辅导整合于统一前后端分离工程中，构建“选课学习—资源练习—测评反馈—智能推荐”的教学闭环。

系统采用 SpringBoot + Vue3 前后端分离架构，依托 JWT 实现学生、教师与管理员三类角色的权限隔离与协同操作；支持学习进度实时记录、测验自动阅卷评分、课程个性化推荐及 ECharts 学习看板可视化分析，适合作为毕业设计、课程设计与智慧教育信息化实践参考。

## 主要功能模块

- **多角色认证与平台用户管理**：支持学生、教师与管理员通过 JWT 令牌安全登录，管理员在后台统一管理全站用户账号、角色权限与基础信息
- **课程体系与章节大纲学习**：支持多级树形课程分类管理与课程发布上下架，教师可编排多级教学章节，学生按分类检索课程并加入我的课程学习
- **多媒体学习资源上传与共享**：支持教师上传文档、视频、音频等多种教学资源并关联至课程章节，学生可在学习资源中心在线预览与下载复习
- **在线作业布置与批改反馈**：教师可针对课程发布作业任务与截止要求，学生在线提交作业内容及附件，教师在后台逐一评阅打分并反馈评语
- **在线测验组卷与自动评分**：教师可创建测验题库并组卷发布，学生在线限时作答提交后由系统自动核验客观题得分并展示详细测验结果
- **学习计划制定与进度追踪**：支持学生创建个人阶段性学习计划与目标任务，系统自动记录各章节学习完成度并实时更新课程整体学习进度
- **课程评论与学习社区讨论**：提供课程评价打分与课堂讨论区互动能力，支持师生围绕课程难点发帖答疑与交流心得，营造活跃线上学习氛围
- **AI 学习助手与个性化推荐**：集成 AI 智能问答对话模块并结合学生历史选课与学习进度生成个性化课程推荐，提升自主学习效率
- **教学数据概览与可视化分析**：基于 ECharts 在仪表盘集中展示平台课程规模、学生学习进度、作业测验成绩分布及活跃统计指标

## 技术架构

- **后端**：Spring Boot 2.4.0 + MyBatis-Plus + MyBatis-Plus Join + JWT + Hutool + Lombok
- **前端**：Vue 3 + TypeScript + Vue Router + Pinia + Element Plus + ECharts + Axios + Vite
- **数据库**：MySQL 8.0

<!-- screenshots-start -->
## 系统截图

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/personalized_learning/01-%E7%99%BB%E5%BD%95%E9%A1%B5%E9%9D%A2.png" alt="01-登录页面" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/personalized_learning/02-%E9%A6%96%E9%A1%B5.png" alt="02-首页" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/personalized_learning/03-%E8%AF%BE%E7%A8%8B%E5%88%97%E8%A1%A8.png" alt="03-课程列表" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/personalized_learning/04-%E6%88%91%E7%9A%84%E8%AF%BE%E7%A8%8B.png" alt="04-我的课程" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/personalized_learning/05-%E4%BD%9C%E4%B8%9A%E5%88%97%E8%A1%A8.png" alt="05-作业列表" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/personalized_learning/06-%E5%AD%A6%E4%B9%A0%E8%B5%84%E6%BA%90.png" alt="06-学习资源" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/personalized_learning/07-%E7%AE%A1%E7%90%86%E5%90%8E%E5%8F%B0%E7%B3%BB%E7%BB%9F%E6%A6%82%E8%A7%88.png" alt="07-管理后台系统概览" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/personalized_learning/08-%E7%AE%A1%E7%90%86%E5%90%8E%E5%8F%B0%E7%94%A8%E6%88%B7%E7%AE%A1%E7%90%86.png" alt="08-管理后台用户管理" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/personalized_learning/%E8%AE%BA%E6%96%87%E5%9B%BE1.png" alt="论文图1" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/personalized_learning/%E8%AE%BA%E6%96%87%E5%9B%BE2.png" alt="论文图2" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/personalized_learning/UML%E5%9B%BE%E5%88%97%E8%A1%A8.png" alt="UML图列表" width="600" />

<!-- screenshots-end -->

---

## 接毕业设计和论文

### 作者微信：vvsgxmn  (支持修改、 部署调试、 支持代做毕设)

### 接网站建设、小程序

### 选题+开题报告+任务书+程序定制+安装调试+论文+答辩ppt 都可以做

### 购买地址：[https://www.vvxx.love](https://www.vvxx.love)（vv毕设网）

### 支持 **一键生成 UML 图**：上传项目压缩包即可自动产出功能模块图、用例图、流程图、E-R 图、时序图等全套毕设图表。

### 提供 **免费配套软件下载 + 安装说明 + 部署教程**

![vv毕设网 - 一键画图](https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/uml-draw.png)

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/image-20260825133349317.png" alt="image-20260825133349317" />

⚠️ Bug添加微信**免费修复**，免费修复。其他平台的私信一律不管（微信方便发送文件）
