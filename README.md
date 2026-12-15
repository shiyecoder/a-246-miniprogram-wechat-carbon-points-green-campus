# 基于SpringBoot+微信小程序的融合碳积分与绿色消费导向的校园订餐系统设计与实现

**项目编号** `A-246`  
**技术栈** SpringBoot

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-246，基于SpringBoot+微信小程序的融合碳积分与绿色消费导向的校园订餐系统设计与实现」。具体材料以回复为准。

## 项目简介

后台管理系统（Vue3 + Element Plus）：供管理员使用。

**微信小程序**　供学生用户使用。

后端服务（SpringBoot + MyBatis + MySQL）：提供API接口。

为管理员提供用户、换货、订单、轮播图、碳排、分类等后台管理能力，保证基础数据可维护、业务记录可追溯。

**功能范围覆盖**　菜品碳排放标识、低碳套餐推荐、点餐与支付、碳积分累计、积分商城兑换、商家订单处理。

#### 适用角色

- **管理员（admin）**　系统管理，管理菜品、订单、用户、碳积分规则、兑换商品等。
- **商家（merchant）**　管理自己店铺的菜品、处理订单。
- **学生用户（user）**　浏览菜品、下单、查看碳积分、兑换奖励。
- 菜单根据角色权限动态获取。

#### 核心功能

**首页仪表盘**

今日订单数统计（折线图/数字卡片）。用户碳积分排行TOP10（柱状图）。

**菜品管理**

菜品列表（分页、搜索、按分类筛选）。设置菜品碳积分值（绿色菜品标识）。

**订单管理**

订单列表（分页、搜索、按状态筛选）。下单（选择是否使用一次性餐具、是否自带餐具）。

**碳积分规则管理**

- **规则类型**　不使用一次性餐具、选择绿色菜品、自带餐具等。
- 设置每种行为对应的积分值。

兑换状态管理（待发放/已发放）。

隐藏"菜单管理"选项（在菜单管理和分配菜单中）。

上传/更换头像（右上角同步显示）。

推荐菜品（绿色菜品优先展示）。

菜品详情页（图片、描述、价格、碳积分标识）。

**其他要求**

图片使用上传组件，不使用URL。文件上传保存到D盘项目同名目录。SQL测试数据时间分散真实。

- **界面采用经典后台三栏结构**　顶部栏（系统名称 + 当前用户 + 退出） + 左侧菜单（按模块折叠） + 右侧内容区（路由视图）。菜单项与路由表一一对应，登录后按角色加载。

- **展示列**　关联用户ID / 商家名称 / 商家Logo / 商家描述 / 店铺地址 / 联系电话 / 营业时间 / 状态：0-关闭 1-营业。

- **展示列**　所属商家ID / 所属分类ID / 菜品名称 / 菜品图片 / 价格 / 菜品描述 / 是否绿色菜品：0-否 1-是 / 可获得碳积分。

**界面设计原则**

- **布局**　管理端固定侧边栏 + 自适应内容区。小程序单列纵向滚动，底部 tabBar 不超过 5 项。
- **适配**　管理端最小宽度 1280px。小程序适配 iPhone 与主流安卓机型安全区。

**安全设计**

- **认证机制**　登录成功后签发 Token，后续请求在请求头携带。服务端拦截器统一校验。
- **越权防护**　查询与修改操作均带当前登录用户 ID 作为条件，防止通过改 URL 参数访问他人数据。

**性能优化**

- **分页查询**　列表接口统一使用分页参数（pageNum / pageSize），数据库层 LIMIT，避免全表返回。
- **索引**　主键与常用查询字段（如 sys_menu、sys_role、sys_role_menu）建立索引，16 张表带显式索引定义。
- **静态资源**　图片统一存放于 uploads / static 目录，由服务端直接返回，避免重复读写数据库。

#### 系统设计

请求自上而下穿过各层，返回值再自下而上封装。跨域、登录态校验等横切逻辑放在拦截器 / 中间件中统一处理，避免在每个接口里重复编写。

## 界面截图

[![演示视频 01:42](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-246/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-246/01.jpg)
[![系统首页](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-246/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-246/02.jpg)

[![登录页面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-246/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-246/03.jpg)
[![商家管理](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-246/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-246/04.jpg)

[![用户管理](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-246/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-246/05.jpg)
[![菜品管理](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-246/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-246/06.jpg)

[![订单管理](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-246/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-246/07.jpg)
[![系统界面8](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-246/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-246/08.jpg)

图片来自演示视频截帧、项目文档中的界面图。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-246」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
