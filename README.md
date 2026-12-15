# 基于SpringBoot+Vue的手机仓库管理系统的设计与实现

**项目编号** `A-133`  
**技术栈** SpringBoot / Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-133，基于SpringBoot+Vue的手机仓库管理系统的设计与实现」。具体材料以回复为准。

## 项目简介

管理人员可以通过数据看板直观了解库存状况、出入库趋势和品牌分布。

为管理员提供库存、角色、用户、商品、客户、仪表盘等后台管理能力，保证基础数据可维护、业务记录可追溯。

在部署上只依赖 JDK 运行环境与 MySQL，不引入 Redis、消息队列等中间件，保证在单机上可完整运行。

后端由 ExportController、PhoneProductController 承载，对应前端页面 1 个。

#### 适用角色

- **管理员**　系统最高权限，负责全局监管、用户管理、数据维护、统计分析。
- 分配菜单权限（树形菜单勾选）。
- **超级管理员**　全量统计卡片（产品数、品牌数、仓库数、库存总量、今日出入库、预警数）+ 月度趋势图 + 仓库库存分布图 + TOP10产品图 + 品牌出入库占比图。
- **仓库管理员**　今日出入库统计 + 库存总量 + 预警数量 + 预警产品列表 + 快捷操作按钮 + 月度趋势图。
- **普通员工**　欢迎信息 + 基础统计（产品数、品牌数、仓库数）+ 仓库库存分布图。

#### 核心功能

**系统特点**

- **角色差异化首页**　支持超级管理员、仓库管理员、普通员工三种角色，每种角色拥有独立设计的首页和功能权限。
- **数据可视化**　通过ECharts图表展示月度趋势、品牌占比、仓库分布等多维度统计。

- **界面采用经典后台三栏结构**　顶部栏（系统名称 + 当前用户 + 退出） + 左侧菜单（按模块折叠） + 右侧内容区（路由视图）。菜单项与路由表一一对应，登录后按角色加载。

- **展示列**　产品ID / 仓库ID / 库存数量 / 预警数量 / 库位 / 创建时间 / 更新时间。
- **展示列**　产品名称 / 品牌ID / 型号 / 颜色 / 存储容量 / 运行内存 / 单价 / 产品图片路径。

- **布局**　管理端固定侧边栏 + 自适应内容区。小程序单列纵向滚动，底部 tabBar 不超过 5 项。

系统通过查询当日已生成的入库单号数量，自动递增序号，确保唯一性。

当库存表中某条记录的 quantity（库存数量）≤ warning_quantity（预警数量）时，该记录被视为预警状态。系统提供专门的预警查询接口。

本系统使用Spring AOP切面自动拦截Controller层的所有操作，记录操作日志。

系统支持将产品列表、库存列表、入库记录、出库记录导出为Excel文件。

系统使用PageHelper分页插件实现分页查询，对Service层透明封装。

系统为三种角色设计了不同的首页组件，通过Dashboard.vue作为分发器，根据用户的roleId动态渲染对应的首页组件。

该模块的接口由框架路由直接映射到处理函数，核心逻辑集中在服务端对数据表的读写与参数校验上。请求参数与返回结构遵循第 2 章 3.4 节的统一约定。

本系统采用静态路由 + 动态路由结合的方式。基础路由（登录、注册、布局）为静态配置，业务页面路由根据用户角色从后端获取菜单数据后动态注册。

- **事务管理**　入库/出库/盘点确认等操作使用@Transactional保证数据一致性。

## 界面截图

[![演示视频 00:10](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-133/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-133/01.jpg)
[![演示视频 00:12](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-133/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-133/02.jpg)

[![登录页面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-133/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-133/03.jpg)
[![角色菜单分配页面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-133/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-133/04.jpg)

[![产品管理页面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-133/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-133/05.jpg)
[![新增入库表单页面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-133/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-133/06.jpg)

[![出库管理列表页面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-133/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-133/07.jpg)
[![库存盘点页面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-133/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-133/08.jpg)

[![库存预警页面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-133/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-133/09.jpg)
[![管理员数据看板页面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-133/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-133/10.jpg)

图片来自演示视频截帧、项目文档中的界面图。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-133」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
