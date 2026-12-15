# 基于JavaWeb的高校实验室管理系统的设计与实现

**项目编号** `A-040`  
**技术栈** Java

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-040，基于JavaWeb的高校实验室管理系统的设计与实现」。具体材料以回复为准。

## 项目简介

本系统面向高校实验室日常管理场景，覆盖实验室、设备、课表、预约、用电、成绩、公告、留言、统计分析等业务，并通过完整的 RBAC（菜单 / 角色 / 用户）权限体系，按角色动态加载左侧导航菜单。

为管理员提供设备、用户、仪表盘、房间、登录、角色等后台管理能力，保证基础数据可维护、业务记录可追溯。

**功能范围覆盖**　实验室与设备台账、课表管理、实验室预约、时段冲突校验、设备借用归还、用电统计。

#### 核心功能

**系统管理（仅超级管理员）**

- **用户管理**　CRUD、重置密码、启停账号、分配角色（含分页、关键字搜索、头像上传）。
- **角色管理**　CRUD、为角色分配菜单（树形勾选）。
- **菜单管理**　CRUD（树形结构）—— 前台导航中此项隐藏，仅可通过直接 URL 访问。
- 菜单分配页中的"菜单管理"节点 不展示给任何角色。

**公告信息**

公告 CRUD（管理员/实验室管理员/教师可发布。其他人只读）。富文本封面图通过图片上传组件上传。

实验室信息 CRUD（编号、名称、位置、容量、负责人、封面图、状态）。

**设备管理**

- 设备信息 CRUD（编号、名称、分类、所属实验室、价值、状态、图片）。
- **设备借用申请**　学生/教师提交，管理员审核归还。
- **设备维修登记**　故障描述、维修人、维修费用、状态。
- 列表均带分页与多条件搜索。

**课表管理**

课表 CRUD（课程名、教师、实验室、周次、星期、节次）。列表分页 + 课程/教师/实验室筛选。

**实验室预约**

学生 / 教师在线预约（实验室、日期、时段、用途）。实验室管理员审核（通过 / 驳回 + 理由）。我的预约 / 全部预约 列表分页。

**实验室用电统计**

用电记录 CRUD（实验室、日期、用电量 kWh、电价、费用）。按月 / 按实验室分组统计图表。列表分页 + 实验室/日期范围搜索。

- **成绩录入（教师录入**　学生、课程、平时分、实验分、总分、评语）。

学生 / 教师提交留言。管理员回复。

**数据统计（后台首页）**

各实验室预约数 Top10（柱状图）。并展示 4 个数字卡片（用户数 / 实验室数 / 设备数 / 待审核预约数）。

**个人信息**

修改基本信息（姓名、性别、电话、邮箱）。上传头像（上传后右上角即时同步显示）。

商业化深蓝主题，自定义背景图。

**界面设计原则**

- **布局**　管理端固定侧边栏 + 自适应内容区。小程序单列纵向滚动，底部 tabBar 不超过 5 项。
- **适配**　管理端最小宽度 1280px。小程序适配 iPhone 与主流安卓机型安全区。

**安全设计**

- **认证机制**　登录成功后签发 Token，后续请求在请求头携带。服务端拦截器统一校验。
- **越权防护**　查询与修改操作均带当前登录用户 ID 作为条件，防止通过改 URL 参数访问他人数据。

**性能优化**

- **分页查询**　列表接口统一使用分页参数（pageNum / pageSize），数据库层 LIMIT，避免全表返回。
- **静态资源**　图片统一存放于 uploads / static 目录，由服务端直接返回，避免重复读写数据库。

#### 系统设计

请求自上而下穿过各层，返回值再自下而上封装。跨域、登录态校验等横切逻辑放在拦截器 / 中间件中统一处理，避免在每个接口里重复编写。

本系统前端为静态页面，未使用前端框架，页面之间通过超链接跳转，数据由后端模板或接口直接渲染。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-040/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-040/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-040/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-040/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-040/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-040/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-040/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-040/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-040/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-040/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-040/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-040/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-040/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-040/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-040/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-040/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-040/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-040/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-040/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-040/10.jpg)

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
