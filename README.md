# 🎓 学生就业跟踪管理系统

> 一个完整的MERN全栈Web应用，用于数字化管理高校校园就业工作——基于MongoDB、Express.js、React.js、Node.js和Bootstrap 5构建。

---

## � 业务介绍

本系统是一个面向高校就业工作的综合管理平台，主要解决以下业务问题：

### 核心业务场景：

1. **学生信息管理**
   - 维护学生完整档案：基本信息、学号、联系方式、专业、年级、成绩、技能等
   - 支持按专业、年级、就业状态等多维度筛选和搜索
   - 记录学生就业状态，自动更新就业标记

2. **企业信息管理**
   - 管理招聘企业信息：公司名称、行业类型、官网、招聘日期、岗位信息等
   - 记录企业薪资范围、招聘要求（最低GPA、允许的挂科数、目标专业）
   - 统计每家企业的录用人数

3. **就业信息管理**
   - 记录学生就业情况：录用企业、薪资、岗位、offer类型（实习/FTE/实习+转正）、日期等
   - 自动更新学生的就业状态
   - 支持就业记录的查询、筛选和统计

4. **数据分析与可视化**
   - 整体就业率统计
   - 各专业就业情况对比
   - 薪资分布分析
   - 月度就业趋势
   - 企业招聘数量排名
   - 多维度图表展示

5. **个人中心**
   - 学生可查看个人档案、成绩、技能
   - 上传/下载简历
   - 查看就业状态
   - 修改密码

6. **权限管理**
   - 管理员：完整权限，可增删改所有数据
   - 访客：只读权限，可查看所有数据和分析
   - 学生：只能查看和修改自己的信息，上传简历

---

## 🏗️ 系统架构

### 技术栈：

| 层级 | 技术 |
|------|------|
| **前端** | React 18、Bootstrap 5、Chart.js、react-chartjs-2 |
| **后端** | Node.js、Express.js |
| **数据库** | MongoDB + Mongoose |
| **认证** | JWT (JSON Web Tokens) + Google OAuth |
| **文件上传** | Multer（简历PDF上传） |
| **图表** | Chart.js / react-chartjs-2 |
| **样式** | Bootstrap 5 + 自定义CSS |

### 项目结构：

```
Student-Placement-Tracker-web/
├── server/                  # Express + MongoDB 后端
│   ├── models/              # Mongoose 数据模型
│   │   ├── User.js          # 用户模型
│   │   ├── Student.js       # 学生模型
│   │   ├── Company.js       # 企业模型
│   │   ├── Placement.js     # 就业记录模型
│   │   └── Interview.js     # 面试记录模型
│   ├── routes/              # REST API 路由
│   │   ├── auth.js          # 认证路由
│   │   ├── students.js      # 学生路由
│   │   ├── companies.js     # 企业路由
│   │   ├── placements.js    # 就业路由
│   │   ├── interviews.js    # 面试路由
│   │   ├── stats.js         # 统计路由
│   │   ├── profile.js       # 个人资料路由
│   │   ├── calendar.js      # 日历路由
│   │   └── contact.js       # 联系路由
│   ├── middleware/
│   │   └── auth.js          # JWT 认证中间件
│   ├── seed/
│   │   └── seed.js          # 演示数据生成脚本
│   ├── uploads/             # 简历PDF存储目录
│   ├── database.js          # 数据库连接
│   └── index.js             # 后端入口文件
│
└── client/                  # React 前端
    ├── public/
    │   ├── index.html
    │   └── dummy.pdf
    └── src/
        ├── pages/           # 页面组件
        │   ├── Dashboard.js # 仪表板
        │   ├── Students.js  # 学生列表
        │   ├── Companies.js # 企业列表
        │   ├── Placements.js # 就业记录
        │   ├── Analytics.js # 数据分析
        │   ├── Profile.js   # 个人中心
        │   ├── Login.js     # 登录
        │   └── ...
        ├── components/      # 通用组件
        ├── context/         # React Context
        │   ├── AuthContext.js  # 认证上下文
        │   └── ThemeContext.js # 主题上下文
        ├── utils/           # 工具函数
        │   ├── api.js       # API调用封装
        │   └── ...
        ├── App.js           # 主应用组件
        └── index.js         # 前端入口文件
```

### 核心数据模型：

1. **Student（学生）**
   - 基本信息：姓名、学号、邮箱、电话、性别
   - 学业信息：专业、年级、CGPA、10年级成绩、12年级成绩、挂科数
   - 技能与社交：技能列表、LinkedIn、GitHub
   - 就业信息：是否就业、就业详情（企业、薪资、岗位、offer类型、日期）
   - 简历：简历文件路径

2. **Company（企业）**
   - 基本信息：名称、Logo、行业类型、官网、企业类型、招聘日期
   - 招聘信息：岗位列表、薪资范围、录用人数
   - 招聘要求：最低CGPA、最大挂科数、目标专业

3. **Placement（就业记录）**
   - 关联信息：学生、企业
   - 就业详情：薪资、岗位、offer类型、日期、地点、状态
   - 备注信息

4. **User（用户）**
   - 身份认证：邮箱、密码（加密）
   - 角色权限：admin（管理员）、viewer（访客）、student（学生）

---

## 🚀 启动方式

### 前置要求

- Node.js v16+
- MongoDB（本地运行或使用MongoDB Atlas）

### 1. 安装依赖

在根目录下执行以下命令安装所有依赖：

```bash
npm run install:all
```

或者分别安装后端和前端依赖：

```bash
# 安装后端依赖
cd server
npm install

# 安装前端依赖
cd ../client
npm install
```

### 2. 配置环境变量

#### 后端配置：

进入server目录，复制示例配置文件：

```bash
cd server
copy .env.example .env
```

编辑`.env`文件，填写你的配置：

```env
PORT=5000
MONGO_URI=mongodb+srv://youruser:yourpassword@cluster0.xxxxx.mongodb.net/placement_tracker
JWT_SECRET=your_secret_key_here
CLIENT_URL=http://localhost:3000
NODE_ENV=development
```

#### 前端配置（可选）：

进入client目录：

```bash
cd client
copy .env.example .env
```

### 3. 初始化演示数据

在根目录或server目录下执行：

```bash
npm run seed
```

这会自动生成约120名学生、12家企业和约78条就业记录的演示数据。

### 4. 启动项目

#### 方式一：同时启动前后端（推荐）

在根目录下执行：

```bash
npm run dev
```

这会使用concurrently同时启动后端和前端。

#### 方式二：分别启动

**启动后端：**

```bash
cd server
npm run dev
```
后端将在 http://localhost:5000 运行

**启动前端：**

打开新的终端窗口：

```bash
cd client
npm start
```
前端将在 http://localhost:3000 运行

---

## 🔐 演示登录账号

| 角色 | 邮箱 | 密码 | 权限 |
|------|------|------|------|
| 🛡️ 管理员 | admin@college.edu | admin123 | 完整权限——增删改所有数据 |
| 👁️ 访客 | viewer@college.edu | viewer123 | 只读权限——查看数据和分析 |
| 🎓 学生 | 使用学号注册 | — | 查看自己的档案、上传简历、查看就业状态 |

---

## � 系统功能模块

### 主要功能：

1. **📊 仪表板** - KPI卡片、就业率横幅、专业分布图、饼图、热门企业表格
2. **👥 学生管理** - 完整列表，支持搜索、专业/年级/状态筛选、分页、可点击的个人档案
3. **🏢 企业管理** - 卡片网格展示，包含薪资范围、提供岗位、招聘要求、录用人数
4. **🏆 就业记录** - Offer记录，自动状态更新，薪资高亮，offer类型徽章
5. **📈 数据分析** - 7+ 图表——柱状图、折线图、饼图、雷达图、双轴趋势图、企业分布图
6. **👤 个人中心** - 学生标签页——学业信息、简历上传、就业状态、修改密码
7. **📅 日历管理** - 面试和招聘日程安排
8. **💬 联系功能** - 消息发送功能
9. **🔐 认证授权** - JWT登录、Google OAuth、基于角色的访问控制
10. **🌙 深色模式** - 完整的深色/浅色模式切换，使用localStorage持久化

---

## 📡 API 接口文档

### 认证相关
```
POST   /api/auth/register        # 注册（学生需提供学号）
POST   /api/auth/login           # 登录
GET    /api/auth/me              # 获取当前用户信息
GET    /api/auth/google          # Google OAuth登录
```

### 学生管理
```
GET    /api/students             # 获取所有学生（支持筛选：search、branch、batch、isPlaced、page）
POST   /api/students             # 添加学生（管理员）
PUT    /api/students/:id         # 更新学生信息（管理员）
DELETE /api/students/:id         # 删除学生（管理员）
```

### 企业管理
```
GET    /api/companies            # 获取所有企业（支持筛选：search、industry）
POST   /api/companies            # 添加企业（管理员）
DELETE /api/companies/:id        # 删除企业（管理员）
```

### 就业记录
```
GET    /api/placements           # 获取所有就业记录（支持筛选：offerType、status）
POST   /api/placements           # 记录就业——自动更新学生状态（管理员）
DELETE /api/placements/:id       # 删除就业记录（管理员）
```

### 统计分析
```
GET    /api/stats/overview       # KPI数据（支持按年级筛选）
GET    /api/stats/branch-wise    # 各专业就业人数
GET    /api/stats/package-distribution  # 薪资分布
GET    /api/stats/monthly-trend  # 月度就业趋势
GET    /api/stats/company-wise   # 热门企业排名
GET    /api/stats/batches        # 可用年级列表
```

### 个人中心
```
GET    /api/profile              # 获取我的档案和学生信息
PUT    /api/profile              # 更新姓名、电话、LinkedIn、GitHub
POST   /api/profile/resume       # 上传简历PDF（仅学生）
PUT    /api/profile/change-password  # 修改密码
```

---

## 💡 项目特色

1. **完整的MERN架构** - 现代化的全栈开发技术栈
2. **角色权限管理** - 清晰的三层权限体系（管理员/访客/学生）
3. **丰富的数据可视化** - 多种图表展示就业数据
4. **响应式设计** - 使用Bootstrap 5，适配各种设备
5. **深色/浅色主题** - 支持主题切换
6. **演示数据生成** - 一键生成完整的演示数据
7. **简历上传功能** - 支持PDF简历的上传和下载
8. **JWT认证** - 安全的身份认证机制

---

## � 可持续发展目标（SDGs）

| SDG | 对应关系 |
|-----|---------|
| 🎓 SDG 4 — 优质教育 | 提高高校就业流程的透明度 |
| 💼 SDG 8 — 体面工作和经济增长 | 高效连接学生与就业机会 |
| 🏗️ SDG 9 — 产业、创新和基础设施 | 推动教育机构的数字化基础设施建设 |

---

## 🔮 未来展望

- [ ] 企业到访时向符合条件的学生发送邮件通知
- [ ] 基于CGPA、专业、挂科数自动筛选合格学生
- [ ] 导出就业报告为Excel/PDF格式
- [ ] 使用机器学习进行就业预测
- [ ] 已就业学生的面试经验分享板块
- [ ] 使用React Native开发移动应用

---

## 📄 许可证

本项目是开源的，采用 [MIT License](LICENSE)。

---

<div align="center">
  <p>⭐ 如果这个项目对你有帮助，请给个Star！</p>
  <p>❤️ 用心解决实际问题</p>
</div>
