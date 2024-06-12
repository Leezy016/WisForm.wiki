慧集小组软件工程课程设计项目  学科/专业事项数据采集平台  

---

![wisformlogo](img/WisFormLogo.png)

---

## 项目介绍  
学科申报、专业评估等工作中，需要频繁采集各种信息。但传统的数据采集工作往往面临着需求多变、任务繁重的挑战。不同的采集任务可能需要不同时间段的数据，涉及的字段也各不相同，从而导致了大量的重复性劳动。  
本项目旨在开发一个灵活的数据采集系统，以解决信息采集过程中的重复性劳动问题，实现数据的最大程度复用。  

| 功能点  | 描述                                                            |
| ---- | ------------------------------------------------------------- |
| 数据存储 | 系统能够灵活管理和保存已采集的信息，支持不同采集任务的数据定义和复用。                           |
| 问卷定义 | 系统能够定义数据采集表，并将其映射到数据存储上，支持采集表中成分的灵活性和多样性。                     |
| 问卷收集 | 系统允许通过Web方式发布问卷进行数据采集。支持特定用户填报。填写问卷时系统能自动检测并提示已有信息，减少用户的重复输入。 |
| 结果查看 | 系统允许用户根据身份有限制地查看填报的数据，支持数据的分级管理。                              |
| 用户管理 | 系统支持用户管理，区分不同成员的权限。                                           |

课程设计题目详情  [Requirement](https://github.com/Leezy016/WisForm/wiki/Requirement)    
## 开发团队  
### 成员  
[aoliliaoao](https://github.com/aoliliaoao)  
[Leezy](https://github.com/Leezy016)  
[lmeey](https://github.com/lmeey)  
[pppopooppp](https://github.com/pppopooppp)  
[JasmineHatake](https://github.com/JasmineHatake)  
### 分工  
参考  极限编程  [Extreme Programming: A Gentle Introduction.](http://www.extremeprogramming.org/)  
  
结对编程  测试驱动  持续集成  

| 人员            | 任务                |
| ------------- | ----------------- |
| aoliliaoao    | 前端 测试 数据库维护       |
| Leezy         | 数据库设计 文档管理 项目仓库维护 |
| JasmineHatake | 前端 部署             |
| lmeey         | 后端 测试             |
| pppopooppp    | 后端 测试             |

具体时间安排  [Tasks](https://github.com/Leezy016/WisForm/wiki/Tasks)  

## 开发环境  

| 工具            | 说明                               | 版本   |
| ------------- | -------------------------------- | ---- |
| IntelliJ IDEA | 集成开发环境（IDE），代码编写、调试和优化的主要工具      | 2023 |
| VS Code       | 代码编辑器，高可拓展性与可定制性，内置Git集成         | 1.89 |
| JDK           | 运行、编译和调试Java程序所需的工具和库            | 17   |
| Maven         | 项目依赖管理和构建自动化工具，帮助开发者定义项目构建的生命周期  | 3.8  |
| Springboot    | Web后端应用搭建和开发框架，适用于快速创建独立的、生产级别应用 | 3    |
| Vue           | Web前端框架，构建用户界面，易上手，能与其他库或现有项目集成  | 3    |
| Neo4j         | 高性能图数据库，数据以节点和边存储，适用于复杂数据关系和模式   | 1.5  |
| Postman       | 测试API接口，确保数据的正确传输和功能的正确实现        | 11   |
| Git           | 项目版本控制和代码协作                      | 2.4  |
| Github        | 项目代码(Code)和文档(Wiki)远程仓库          | -    |

部分工具使用说明  [Workflow](https://github.com/Leezy016/WisForm/wiki/Workflow)  
## 系统设计  
### 总体  
框图  
### 数据  
数据库设计  [DatabaseDesign](https://github.com/Leezy016/WisForm/wiki/DatabaseDesign)  
### 流程  
项目流程图
![projectFlowChart](img/projectFlowChart.png)    
### 界面  
页面展示及说明  [Pages](https://github.com/Leezy016/WisForm/wiki/Pages)  
## 系统测试  
单元测试说明  [Tests](https://github.com/Leezy016/WisForm/wiki/Tests)  
## 部署运行  
Docker 部署步骤  [Deployment](https://github.com/Leezy016/WisForm/wiki/Deployment)  