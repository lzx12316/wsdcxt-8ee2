# 网上点餐系统

> 🎓 **计算机毕业设计 · 网上点餐系统**
>
> 本仓库只放**项目介绍 + 运行截图**（截图是站点带水印的原图，存在仓库 `images/` 里）。
>
> 👉 **完整可运行源码 / 数据库脚本 / 部署文档：[点我获取](https://geekcode.top/archives/%E7%BD%91%E4%B8%8A%E7%82%B9%E9%A4%90%E7%B3%BB%E7%BB%9F?utm_source=github)**
>
> 💬 咨询微信：**ir9372**　|　🌐 更多项目：[极客代码 geekcode.top](https://geekcode.top/?utm_source=github)
>
> 📌 项目详情页：<https://geekcode.top/archives/%E7%BD%91%E4%B8%8A%E7%82%B9%E9%A4%90%E7%B3%BB%E7%BB%9F?utm_source=github>


<table><td width="230" align="center"><a href="https://geekcode.top/?utm_source=github"><img src="images/29.jpg" alt="微信名片" width="220"></a><br><b>扫码加微信 ir9372</b></td><td valign="middle">📦 源码 = 项目介绍 + 全部运行截图 + 数据库 + 部署文档<br>👉 点上方任意截图，直接跳到 <b>极客代码 geekcode.top</b> 详情页</td></table>

---

<h1>网上点餐系统</h1>
<h2>项目概述</h2>
<p>网上点餐系统面向餐饮门店与线上用户，提供美食店、美食信息、美食评价、美食资讯、美食分类、订单、收藏等内容的浏览与管理。系统采用 Spring Boot + MyBatis-Plus + Shiro 构建后端服务，并结合 Vue 实现前台用户端与后台管理端。普通用户可注册登录、浏览美食资源、查看个人中心、收藏与订单信息；管理员可在后台维护美食店、分类、信息、评价、资讯、订单、用户、收藏及轮播图等数据。项目适用于餐饮门店线上展示、用户信息查阅与后台内容管理的毕业设计场景。</p>
<h2>技术架构</h2>
<h3>前后端架构</h3>
<p>项目采用 <code>vue-integrated</code> 集成方式，前端页面与后端服务共同构成完整系统。浏览器端负责前台用户页面与后台管理页面的展示与交互，后端通过 Spring Boot 提供 Web 服务能力，控制器层负责接收请求、组织业务处理并返回页面或接口所需数据。</p>
<p><a href="https://geekcode.top/archives/%E7%BD%91%E4%B8%8A%E7%82%B9%E9%A4%90%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/01.jpg" alt="架构图"></a></p>
<p>后端控制器覆盖前台与后台主要业务入口，包括：</p>
<ul>
<li><code>CommonController</code>：公共能力接口。</li>
<li><code>ConfigController</code>：系统配置相关接口。</li>
<li><code>FileController</code>：文件相关接口。</li>
<li><code>MeishidianController</code>：美食店业务接口。</li>
<li><code>MeishidingdanController</code>：美食订单业务接口。</li>
<li><code>MeishifenleiController</code>：美食分类业务接口。</li>
<li><code>MeishipingjiaController</code>：美食评价业务接口。</li>
<li><code>MeishixinxiController</code>：美食信息业务接口。</li>
<li><code>NewsController</code>：美食资讯业务接口。</li>
<li><code>StoreupController</code>：收藏业务接口。</li>
<li><code>UserController</code>：用户登录注册与账号相关接口。</li>
<li><code>YonghuController</code>：用户业务数据接口。</li>
</ul>
<h3>数据库设计要点</h3>
<p>系统数据库围绕网上点餐业务的多个核心对象进行组织，主要包括：</p>
<ul>
<li>用户信息：支撑前台注册、登录、个人中心与后台用户管理。</li>
<li>美食店信息：支撑前台美食店列表、详情与后台美食店管理。</li>
<li>美食分类信息：支撑前台分类浏览与后台分类维护。</li>
<li>美食信息：支撑前台美食内容展示与后台内容维护。</li>
<li>美食评价信息：支撑前台评价列表、详情与后台评价管理。</li>
<li>美食资讯信息：支撑前台资讯展示与后台资讯管理。</li>
<li>美食订单信息：支撑前台订单列表、详情与后台订单管理。</li>
<li>收藏信息：支撑前台我的收藏与后台收藏管理。</li>
<li>配置信息：支撑系统配置与轮播图等内容管理。</li>
</ul>
<p>数据访问层采用 MyBatis-Plus 与 MyBatis Spring Boot Starter，结合 MySQL 驱动完成关系型数据持久化。系统通过 Shiro 提供认证与授权能力，保障前台用户与后台管理员访问边界。</p>
<h3>核心技术选型理由</h3>
<ul>
<li>Spring Boot：用于快速搭建后端 Web 服务，减少配置复杂度，便于与 MyBatis-Plus、Shiro 等组件集成。</li>
<li>MyBatis-Plus：用于简化数据库访问与业务数据维护，适配后台管理中的列表、详情、查询与数据维护需求。</li>
<li>Shiro：用于实现用户登录认证、权限控制和访问保护，满足前台用户端与后台管理端分离的安全要求。</li>
<li>MySQL：用于存储用户、美食店、美食信息、美食评价、美食资讯、美食订单、收藏与配置等业务数据。</li>
<li>Vue 集成方案：用于组织前台页面与后台管理页面，使系统具备完整的用户端与管理端界面。</li>
</ul>
<h2>功能模块</h2>
<h3>前台用户端</h3>
<table>
<thead>
<tr>
<th>模块</th>
<th>主要功能</th>
</tr>
</thead>
<tbody><tr>
<td>前台首页</td>
<td>展示系统入口、导航菜单与主要业务内容，作为用户访问系统的起始页面。</td>
</tr>
<tr>
<td>用户注册</td>
<td>提供新用户注册入口，用于建立前台用户账号。</td>
</tr>
<tr>
<td>用户登录</td>
<td>提供用户登录入口，用于进入个人中心、收藏、订单等用户专属页面。</td>
</tr>
<tr>
<td>美食店</td>
<td>提供美食店列表与美食店详情浏览，展示门店相关信息。</td>
</tr>
<tr>
<td>美食分类</td>
<td>提供美食分类列表与美食分类详情浏览，用于按分类查看美食内容。</td>
</tr>
<tr>
<td>美食信息</td>
<td>提供美食信息列表与美食信息详情浏览，展示具体菜品或美食内容。</td>
</tr>
<tr>
<td>美食评价</td>
<td>提供美食评价列表与美食评价详情浏览，展示用户对美食相关内容的反馈信息。</td>
</tr>
<tr>
<td>美食资讯</td>
<td>提供美食资讯列表与美食资讯详情浏览，用于查看平台发布的美食新闻或资讯内容。</td>
</tr>
<tr>
<td>个人中心</td>
<td>提供用户个人信息与账号相关功能的集中入口。</td>
</tr>
<tr>
<td>我的收藏</td>
<td>提供前台用户收藏内容的列表展示，便于用户查看已收藏信息。</td>
</tr>
<tr>
<td>美食订单</td>
<td>提供前台美食订单列表与订单详情浏览，便于用户查看订单相关信息。</td>
</tr>
</tbody></table>
<h3>后台管理端</h3>
<table>
<thead>
<tr>
<th>模块</th>
<th>主要功能</th>
</tr>
</thead>
<tbody><tr>
<td>后台登录页</td>
<td>提供管理员登录入口，用于进入后台管理系统。</td>
</tr>
<tr>
<td>后台首页</td>
<td>展示后台管理系统的整体入口与主要管理区域。</td>
</tr>
<tr>
<td>美食店管理</td>
<td>对美食店数据进行维护与管理，支撑前台美食店展示内容。</td>
</tr>
<tr>
<td>美食分类管理</td>
<td>对美食分类数据进行维护与管理，支撑前台分类浏览与分类详情。</td>
</tr>
<tr>
<td>美食信息管理</td>
<td>对美食信息数据进行维护与管理，支撑前台美食信息列表与详情展示。</td>
</tr>
<tr>
<td>美食评价管理</td>
<td>对美食评价数据进行维护与管理，支撑前台评价列表与评价详情展示。</td>
</tr>
<tr>
<td>美食资讯管理</td>
<td>对美食资讯数据进行维护与管理，支撑前台资讯列表与资讯详情展示。</td>
</tr>
<tr>
<td>美食订单管理</td>
<td>对美食订单数据进行维护与管理，支撑后台订单查看与订单业务处理。</td>
</tr>
<tr>
<td>用户管理</td>
<td>对用户信息进行管理，支撑后台用户维护与前台用户数据关联。</td>
</tr>
<tr>
<td>我的收藏管理</td>
<td>对收藏数据进行管理，支撑后台查看与维护用户收藏内容。</td>
</tr>
<tr>
<td>轮播图管理</td>
<td>对轮播图相关内容进行管理，支撑首页展示与系统配置类内容维护。</td>
</tr>
<tr>
<td>系统配置管理</td>
<td>对系统配置数据进行管理，支撑轮播图、展示参数及其他配置类内容。</td>
</tr>
</tbody></table>
<h2>用户角色与权限</h2>
<table>
<thead>
<tr>
<th>角色</th>
<th>主要权限与功能范围</th>
</tr>
</thead>
<tbody><tr>
<td>普通用户</td>
<td>可访问前台首页，完成注册与登录；可浏览美食店、美食分类、美食信息、美食评价、美食资讯；可进入个人中心；可查看我的收藏；可查看美食订单列表与美食订单详情。</td>
</tr>
<tr>
<td>管理员</td>
<td>可访问后台登录页并进入后台首页；可管理美食店、美食分类、美食信息、美食评价、美食资讯、美食订单、用户、我的收藏、轮播图与系统配置等后台业务模块。</td>
</tr>
</tbody></table>
<p>系统通过 Shiro 提供认证与授权控制，使前台用户端与后台管理端在访问入口、页面范围和业务操作边界上相互区分。</p>
<h2>项目特色与创新点</h2>
<ul>
<li>前后端一体化：项目采用 Vue 与 Spring Boot 集成方式，前台用户端与后台管理端共用统一后端服务，便于功能协同与数据一致。</li>
<li>业务覆盖完整：系统围绕美食店、美食分类、美食信息、美食评价、美食资讯、美食订单与收藏等核心内容形成较完整的网上点餐信息管理能力。</li>
<li>用户端与管理端分离：前台面向用户浏览、登录、个人中心、收藏与订单查看，后台面向管理员进行业务数据维护，职责边界清晰。</li>
<li>权限控制明确：引入 Shiro 实现登录认证与访问控制，满足普通用户与管理员分角色使用系统的需求。</li>
<li>数据维护集中化：美食店、美食信息、美食分类、美食评价、美食资讯、美食订单、用户、收藏、轮播图与系统配置均可在后台统一管理，提高运营维护效率。</li>
<li>信息展示友好：前台提供列表与详情页面，便于用户按美食店、分类、信息、评价与资讯等维度浏览内容。</li>
</ul>
<h2>部署环境</h2>
<table>
<thead>
<tr>
<th>环境组件</th>
<th>用途说明</th>
</tr>
</thead>
<tbody><tr>
<td>JDK</td>
<td>提供 Java 运行环境，用于启动 Spring Boot 后端服务。</td>
</tr>
<tr>
<td>MySQL</td>
<td>提供关系型数据库服务，用于存储用户、美食店、美食分类、美食信息、美食评价、美食资讯、美食订单、收藏与配置等业务数据。</td>
</tr>
<tr>
<td>Node.js</td>
<td>提供 Vue 前端项目构建与运行所需环境。</td>
</tr>
<tr>
<td>浏览器</td>
<td>用于访问前台用户端与后台管理端页面。</td>
</tr>
<tr>
<td>Spring Boot 内置 Web 容器</td>
<td>用于承载后端 Web 服务并对外提供访问接口。</td>
</tr>
</tbody></table>
<p>系统运行时需要保证后端服务、数据库服务与前端页面能够正常通信。部署过程中需配置数据库连接信息，并确保 Shiro 认证授权、文件访问、配置管理与各业务控制器能够正常加载。</p>
<h2>五、技术特性</h2>
<ul>
<li>前后端集成部署，前端资源打包至后端 static 目录</li>
<li>使用 MyBatis-Plus 简化数据访问层开发</li>
<li>集成 Shiro 权限框架实现角色权限控制</li>
</ul>
<h2>六、功能模块截图</h2>
<h3>前台用户端</h3>
<h4>前台首页</h4>
<p><a href="https://geekcode.top/archives/%E7%BD%91%E4%B8%8A%E7%82%B9%E9%A4%90%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/02.jpg" alt="前台首页"></a></p>
<h4>前台登录页</h4>
<p><a href="https://geekcode.top/archives/%E7%BD%91%E4%B8%8A%E7%82%B9%E9%A4%90%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/03.jpg" alt="前台登录页"></a></p>
<h4>前台注册页</h4>
<p><a href="https://geekcode.top/archives/%E7%BD%91%E4%B8%8A%E7%82%B9%E9%A4%90%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/04.jpg" alt="前台注册页"></a></p>
<h4>前台-美食店列表</h4>
<p><a href="https://geekcode.top/archives/%E7%BD%91%E4%B8%8A%E7%82%B9%E9%A4%90%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/05.jpg" alt="前台-美食店列表"></a></p>
<h4>前台-美食评价列表</h4>
<p><a href="https://geekcode.top/archives/%E7%BD%91%E4%B8%8A%E7%82%B9%E9%A4%90%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/06.jpg" alt="前台-美食评价列表"></a></p>
<h4>前台-美食信息列表</h4>
<p><a href="https://geekcode.top/archives/%E7%BD%91%E4%B8%8A%E7%82%B9%E9%A4%90%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/07.jpg" alt="前台-美食信息列表"></a></p>
<h4>前台-美食资讯列表</h4>
<p><a href="https://geekcode.top/archives/%E7%BD%91%E4%B8%8A%E7%82%B9%E9%A4%90%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/08.jpg" alt="前台-美食资讯列表"></a></p>
<h4>前台个人中心</h4>
<p><a href="https://geekcode.top/archives/%E7%BD%91%E4%B8%8A%E7%82%B9%E9%A4%90%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/09.jpg" alt="前台个人中心"></a></p>
<h4>前台-我的收藏列表</h4>
<p><a href="https://geekcode.top/archives/%E7%BD%91%E4%B8%8A%E7%82%B9%E9%A4%90%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/10.jpg" alt="前台-我的收藏列表"></a></p>
<h4>前台-美食店-详情</h4>
<p><a href="https://geekcode.top/archives/%E7%BD%91%E4%B8%8A%E7%82%B9%E9%A4%90%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/11.jpg" alt="前台-美食店-详情"></a></p>
<h4>前台-美食评价-详情</h4>
<p><a href="https://geekcode.top/archives/%E7%BD%91%E4%B8%8A%E7%82%B9%E9%A4%90%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/12.jpg" alt="前台-美食评价-详情"></a></p>
<h4>前台-美食信息-详情</h4>
<p><a href="https://geekcode.top/archives/%E7%BD%91%E4%B8%8A%E7%82%B9%E9%A4%90%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/13.jpg" alt="前台-美食信息-详情"></a></p>
<h4>前台-美食资讯-详情</h4>
<p><a href="https://geekcode.top/archives/%E7%BD%91%E4%B8%8A%E7%82%B9%E9%A4%90%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/14.jpg" alt="前台-美食资讯-详情"></a></p>
<h4>前台-美食订单列表</h4>
<p><a href="https://geekcode.top/archives/%E7%BD%91%E4%B8%8A%E7%82%B9%E9%A4%90%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/15.jpg" alt="前台-美食订单列表"></a></p>
<h4>前台-美食分类列表</h4>
<p><a href="https://geekcode.top/archives/%E7%BD%91%E4%B8%8A%E7%82%B9%E9%A4%90%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/16.jpg" alt="前台-美食分类列表"></a></p>
<h4>前台-美食订单-详情</h4>
<p><a href="https://geekcode.top/archives/%E7%BD%91%E4%B8%8A%E7%82%B9%E9%A4%90%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/17.jpg" alt="前台-美食订单-详情"></a></p>
<h4>前台-美食分类-详情</h4>
<p><a href="https://geekcode.top/archives/%E7%BD%91%E4%B8%8A%E7%82%B9%E9%A4%90%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/18.jpg" alt="前台-美食分类-详情"></a></p>
<h3>后台管理端</h3>
<h4>后台-系统配置</h4>
<p><a href="https://geekcode.top/archives/%E7%BD%91%E4%B8%8A%E7%82%B9%E9%A4%90%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/19.jpg" alt="后台-系统配置"></a></p>
<h4>后台首页</h4>
<p><a href="https://geekcode.top/archives/%E7%BD%91%E4%B8%8A%E7%82%B9%E9%A4%90%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/20.jpg" alt="后台首页"></a></p>
<h4>后台-登录</h4>
<p><a href="https://geekcode.top/archives/%E7%BD%91%E4%B8%8A%E7%82%B9%E9%A4%90%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/21.jpg" alt="后台-登录"></a></p>
<h4>后台-美食店</h4>
<p><a href="https://geekcode.top/archives/%E7%BD%91%E4%B8%8A%E7%82%B9%E9%A4%90%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/22.jpg" alt="后台-美食店"></a></p>
<h4>后台-美食订单</h4>
<p><a href="https://geekcode.top/archives/%E7%BD%91%E4%B8%8A%E7%82%B9%E9%A4%90%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/23.jpg" alt="后台-美食订单"></a></p>
<h4>后台-美食分类</h4>
<p><a href="https://geekcode.top/archives/%E7%BD%91%E4%B8%8A%E7%82%B9%E9%A4%90%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/24.jpg" alt="后台-美食分类"></a></p>
<h4>后台-美食评价</h4>
<p><a href="https://geekcode.top/archives/%E7%BD%91%E4%B8%8A%E7%82%B9%E9%A4%90%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/25.jpg" alt="后台-美食评价"></a></p>
<h4>后台-美食信息</h4>
<p><a href="https://geekcode.top/archives/%E7%BD%91%E4%B8%8A%E7%82%B9%E9%A4%90%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/26.jpg" alt="后台-美食信息"></a></p>
<h4>后台-公告信息</h4>
<p><a href="https://geekcode.top/archives/%E7%BD%91%E4%B8%8A%E7%82%B9%E9%A4%90%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/27.jpg" alt="后台-公告信息"></a></p>
<h4>后台-收藏</h4>
<p><a href="https://geekcode.top/archives/%E7%BD%91%E4%B8%8A%E7%82%B9%E9%A4%90%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/28.jpg" alt="后台-收藏"></a></p>

---

## 获取完整源码

| 项目 | 说明 |
| --- | --- |
| 项目名 | 网上点餐系统 |
| 运行截图 | 本文 28 张（站点带水印原图，仓库 `images/` 目录） |
| 完整源码 | [https://geekcode.top/archives/%E7%BD%91%E4%B8%8A%E7%82%B9%E9%A4%90%E7%B3%BB%E7%BB%9F?utm_source=github](https://geekcode.top/archives/%E7%BD%91%E4%B8%8A%E7%82%B9%E9%A4%90%E7%B3%BB%E7%BB%9F?utm_source=github) |
| 咨询微信 | **ir9372**（备注：jingpin-yuanma） |
| 更多项目 | [极客代码 geekcode.top](https://geekcode.top/?utm_source=github) |

> 需要源码、部署、改配置、跑不起来等问题，加微信 ir9372 沟通，说明项目名即可。
