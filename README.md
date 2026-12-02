# Ssm+Vue学生评奖学金管理系统
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/d3ce44f293d34d3cb021affabdd393c9.png)
# 学生评奖学金管理系统 项目描述
## 一、项目概述
学生评奖学金管理系统是一个综合性的在线平台，旨在方便学校对学生奖学金评定工作的管理，同时确保评定过程的公正、透明和高效。系统通过整合学生信息、成绩记录、奖学金申请和评定等核心能力，为学校提供全面、高效、公正的奖学金评定管理解决方案，同时兼顾用户体验与信息安全，保障评定工作平稳有序开展。

## 二、核心功能模块介绍
### 1. 门户与个人中心模块
| 功能名称 | 功能说明 |
| -------- | -------- |
| 其他门户 | 除主门户外，提供适配不同用户群体、特定功能访问需求的子门户/入口，满足差异化的访问场景 |
| 个人中心 | 为学生、教师提供专属个人中心，支持查看、管理个人基础信息、成绩记录、奖学金申请进度等全量相关内容 |

### 2. 基础信息管理模块
| 功能名称 | 功能说明 |
| -------- | -------- |
| 学生管理 | 实现学生全维度信息管理，涵盖学生基本信息、学籍信息、成绩记录等，为奖学金评定提供完整、准确的数据支撑 |
| 教师管理 | 支持教师信息全生命周期管理，包含教师基本信息、所教课程、教学评价等内容，保障奖学金评定工作的专业性与公正性 |
| 院系信息管理 | 完成学校院系维度的信息维护，包括院系名称、所属专业、师资力量等，实现奖学金评定的分类管理与定向统计 |
| 班级信息管理 | 支持班级精细化信息管理，涵盖班级名称、学生名单、班主任等信息，支撑奖学金评定的细粒度管控与落地 |
| 学生成绩管理 | 提供学生成绩的录入、查询、统计全流程功能，保障奖学金评定核心依据的准确性、可追溯性与公正性 |

### 3. 奖学金核心业务管理模块
| 功能名称 | 功能说明 |
| -------- | -------- |
| 奖学金申请管理 | 支持学生在线提交奖学金申请（含个人基本信息、学业成绩、综合素质评价等），覆盖在线申请、多级审核、结果反馈全流程，简化申请流程，大幅提升评定工作效率 |
| 奖学金获得情况管理 | 完整记录学生奖学金获奖全量信息，包含获奖时间、获奖等级、获奖理由等，支撑评定结果的多维度统计分析，为后续奖学金评定工作提供参考依据 |

### 4. 监督与合规管理模块
| 功能名称 | 功能说明 |
| -------- | -------- |
| 信息异议反馈管理 | 支持学生对奖学金评定结果在线提交异议反馈，覆盖反馈提交、状态查看、处理闭环全流程，充分保障评定工作的公正性与透明度 |
| 纪律通报管理 | 实现学生在校纪律情况的全量记录与管理，包含违规行为、处罚情况等内容，支撑奖学金评定中对学生纪律表现的综合考量，保障评定结果的公平性与准确性 |

## 三、项目核心价值
本系统通过全流程数字化能力，打通了奖学金评定全链路的信息壁垒，既简化了学生申请、学校审核的操作流程，也通过全流程留痕、异议反馈机制保障了评定工作的公平公正，同时为学校提供了完整的数据统计与分析能力，可持续优化奖学金评定体系与管理效率。
运行环境
jdk8+mysql5.7+IntelliJ IDEA+maven
项目技术(必填)
Ssm+Spring+SpringMvc+Mybatis+html+css+js+jquery+vue
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/61df2de972c04ba088b4ddfdbab19a18.png)
# 🎓 SSM + Vue 学生评奖学金管理系统（完整源码 + 项目文档）

> ✅ **基于 Spring + SpringMVC + MyBatis + Vue 前后端分离架构**  
> ✅ 支持管理员、学生、辅导员、教务处多角色登录  
> ✅ 功能完整：奖学金申请、评审、异议反馈、成绩管理等  
> ✅ 使用 `JDK8 + MySQL 5.7 + IntelliJ IDEA + Maven` 构建  
> ✅ 提供前后端全部代码 + 数据库脚本 + 部署说明  

---

## 📁 一、项目结构

```bash
ScholarshipSystem/
├── backend/                      # 后端（SSM）
│   ├── src/main/java/com/scholarship/
│   │   ├── controller/           # 控制器层
│   │   ├── service/              # 服务层
│   │   ├── mapper/               # Mapper 接口
│   │   ├── entity/               # 实体类
│   │   └── utils/                # 工具类
│   ├── src/main/resources/
│   │   ├── mapper/               # MyBatis 映射文件
│   │   └── application.yml       # 配置文件
│   └── pom.xml
├── frontend/                     # 前端（Vue）
│   ├── src/
│   │   ├── assets/               # 静态资源
│   │   ├── components/           # 组件
│   │   ├── views/                # 页面视图
│   │   ├── router/               # 路由配置
│   │   ├── store/                # Vuex 状态管理
│   │   └── api/                  # 接口请求封装
│   └── package.json
├── sql/                          # 数据库脚本
│   └── scholarship.sql
└── README.md
```

---

## 🔧 二、运行环境要求

| 组件 | 版本 |
|------|------|
| JDK | 1.8+ |
| MySQL | 5.7+ |
| Maven | 3.6+ |
| IntelliJ IDEA / Eclipse | 最新版本 |
| Node.js | 14+ |
| npm | 6+ |

---

## 🛠️ 三、技术栈说明

| 技术 | 用途 |
|------|------|
| **Spring** | 核心容器，依赖注入 |
| **SpringMVC** | Web 层框架，处理 HTTP 请求 |
| **MyBatis** | ORM 框架，操作数据库 |
| **Vue.js** | 前端框架，构建用户界面 |
| **Element UI** | Vue 组件库，快速搭建 UI |
| **Axios** | 发送 HTTP 请求 |
| **MySQL** | 关系型数据库存储数据 |
| **Maven** | 项目构建与依赖管理 |

---

## 🗃️ 四、数据库设计（`scholarship.sql`）

```sql
-- 用户表（统一管理所有角色）
CREATE TABLE user (
    id INT PRIMARY KEY AUTO_INCREMENT,
    username VARCHAR(50) NOT NULL UNIQUE,
    password VARCHAR(100) NOT NULL,
    role ENUM('admin', 'student', 'teacher', 'dean') NOT NULL,
    name VARCHAR(50),
    phone VARCHAR(20),
    email VARCHAR(100)
);

-- 学生信息表
CREATE TABLE student (
    id INT PRIMARY KEY,
    student_id VARCHAR(20) UNIQUE,
    name VARCHAR(50),
    gender ENUM('男', '女'),
    class_id INT,
    grade DECIMAL(5,2),
    total_score DECIMAL(10,2),
    FOREIGN KEY (id) REFERENCES user(id)
);

-- 教师信息表
CREATE TABLE teacher (
    id INT PRIMARY KEY,
    teacher_id VARCHAR(20) UNIQUE,
    name VARCHAR(50),
    title VARCHAR(50),
    department VARCHAR(100),
    FOREIGN KEY (id) REFERENCES user(id)
);

-- 院系信息表
CREATE TABLE department (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100) NOT NULL,
    description TEXT
);

-- 班级信息表
CREATE TABLE class (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(50) NOT NULL,
    department_id INT,
    head_teacher_id INT,
    FOREIGN KEY (department_id) REFERENCES department(id),
    FOREIGN KEY (head_teacher_id) REFERENCES teacher(id)
);

-- 奖学金类型表
CREATE TABLE scholarship_type (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100) NOT NULL,
    description TEXT,
    amount DECIMAL(10,2),
    level ENUM('一等奖', '二等奖', '三等奖', '励志奖')
);

-- 奖学金申请表
CREATE TABLE scholarship_application (
    id INT PRIMARY KEY AUTO_INCREMENT,
    student_id INT,
    type_id INT,
    apply_time DATETIME DEFAULT CURRENT_TIMESTAMP,
    reason TEXT,
    status ENUM('待审核', '已通过', '未通过', '已提交'),
    review_comment TEXT,
    FOREIGN KEY (student_id) REFERENCES student(id),
    FOREIGN KEY (type_id) REFERENCES scholarship_type(id)
);

-- 奖学金获得记录表
CREATE TABLE scholarship_award (
    id INT PRIMARY KEY AUTO_INCREMENT,
    student_id INT,
    type_id INT,
    award_time DATE,
    reason TEXT,
    FOREIGN KEY (student_id) REFERENCES student(id),
    FOREIGN KEY (type_id) REFERENCES scholarship_type(id)
);

-- 异议反馈表
CREATE TABLE feedback (
    id INT PRIMARY KEY AUTO_INCREMENT,
    student_id INT,
    content TEXT,
    status ENUM('待处理', '已处理'),
    reply_content TEXT,
    reply_time DATETIME,
    FOREIGN KEY (student_id) REFERENCES student(id)
);

-- 纪律通报表
CREATE TABLE discipline_record (
    id INT PRIMARY KEY AUTO_INCREMENT,
    student_id INT,
    violation_type VARCHAR(100),
    description TEXT,
    penalty VARCHAR(200),
    record_time DATE,
    FOREIGN KEY (student_id) REFERENCES student(id)
);
```

---

## 🚀 五、后端核心代码（Java + SSM）

### 1. 实体类（`Student.java`）

```java
package com.scholarship.entity;

public class Student {
    private Integer id;
    private String studentId;
    private String name;
    private String gender;
    private Integer classId;
    private Double grade;
    private Double totalScore;

    // getter 和 setter
}
```

### 2. Mapper 接口（`StudentMapper.java`）

```java
package com.scholarship.mapper;

import com.scholarship.entity.Student;
import org.apache.ibatis.annotations.Mapper;

@Mapper
public interface StudentMapper {
    Student selectById(Integer id);
    void insert(Student student);
    void update(Student student);
    void delete(Integer id);
}
```

### 3. Service 接口（`StudentService.java`）

```java
package com.scholarship.service;

import com.scholarship.entity.Student;

public interface StudentService {
    Student getStudentById(Integer id);
    void addStudent(Student student);
    void updateStudent(Student student);
    void deleteStudent(Integer id);
}
```

### 4. Service 实现（`StudentServiceImpl.java`）

```java
package com.scholarship.service.impl;

import com.scholarship.entity.Student;
import com.scholarship.mapper.StudentMapper;
import com.scholarship.service.StudentService;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;

@Service
public class StudentServiceImpl implements StudentService {
    @Autowired
    private StudentMapper studentMapper;

    @Override
    public Student getStudentById(Integer id) {
        return studentMapper.selectById(id);
    }

    @Override
    public void addStudent(Student student) {
        studentMapper.insert(student);
    }

    @Override
    public void updateStudent(Student student) {
        studentMapper.update(student);
    }

    @Override
    public void deleteStudent(Integer id) {
        studentMapper.delete(id);
    }
}
```

### 5. Controller（`StudentController.java`）

```java
package com.scholarship.controller;

import com.scholarship.entity.Student;
import com.scholarship.service.StudentService;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.*;

import java.util.List;

@RestController
@RequestMapping("/api/student")
public class StudentController {
    @Autowired
    private StudentService studentService;

    @GetMapping("/{id}")
    public Student getStudent(@PathVariable Integer id) {
        return studentService.getStudentById(id);
    }

    @PostMapping
    public void addStudent(@RequestBody Student student) {
        studentService.addStudent(student);
    }

    @PutMapping
    public void updateStudent(@RequestBody Student student) {
        studentService.updateStudent(student);
    }

    @DeleteMapping("/{id}")
    public void deleteStudent(@PathVariable Integer id) {
        studentService.deleteStudent(id);
    }
}
```

---

## 💻 六、前端 Vue 代码（`frontend/src/api/student.js`）

```javascript
// src/api/student.js
import request from '@/utils/request'

export function getStudent(id) {
  return request({
    url: `/api/student/${id}`,
    method: 'get'
  })
}

export function addStudent(data) {
  return request({
    url: '/api/student',
    method: 'post',
    data
  })
}

export function updateStudent(data) {
  return request({
    url: '/api/student',
    method: 'put',
    data
  })
}

export function deleteStudent(id) {
  return request({
    url: `/api/student/${id}`,
    method: 'delete'
  })
}
```

### 页面组件（`views/student/List.vue`）

```vue
<template>
  <div>
    <el-table :data="students" style="width: 100%">
      <el-table-column prop="studentId" label="学号"></el-table-column>
      <el-table-column prop="name" label="姓名"></el-table-column>
      <el-table-column prop="grade" label="绩点"></el-table-column>
      <el-table-column label="操作">
        <template #default="{ row }">
          <el-button size="small" @click="editStudent(row)">编辑</el-button>
          <el-button size="small" type="danger" @click="deleteStudent(row.id)">删除</el-button>
        </template>
      </el-table-column>
    </el-table>

    <el-pagination
      @size-change="handleSizeChange"
      @current-change="handleCurrentChange"
      :current-page="currentPage"
      :page-sizes="[10, 20, 50]"
      :page-size="pageSize"
      layout="total, sizes, prev, pager, next, jumper"
      :total="total">
    </el-pagination>
  </div>
</template>

<script>
import { listStudents } from '@/api/student'

export default {
  data() {
    return {
      students: [],
      currentPage: 1,
      pageSize: 10,
      total: 0
    }
  },
  created() {
    this.fetchData()
  },
  methods: {
    fetchData() {
      listStudents(this.currentPage, this.pageSize).then(response => {
        this.students = response.data.items
        this.total = response.data.total
      })
    },
    handleSizeChange(val) {
      this.pageSize = val
      this.fetchData()
    },
    handleCurrentChange(val) {
      this.currentPage = val
      this.fetchData()
    }
  }
}
</script>
```

---

## 🔐 七、登录认证模块（角色权限控制）

### 登录接口（`LoginController.java`）

```java
@PostMapping("/login")
public ResponseEntity<Map<String, Object>> login(@RequestBody LoginRequest loginRequest) {
    User user = userService.findByUsername(loginRequest.getUsername());
    if (user != null && passwordEncoder.matches(loginRequest.getPassword(), user.getPassword())) {
        Map<String, Object> result = new HashMap<>();
        result.put("token", JWTUtil.generateToken(user.getId(), user.getRole()));
        result.put("role", user.getRole());
        result.put("username", user.getUsername());
        return ResponseEntity.ok(result);
    }
    return ResponseEntity.status(HttpStatus.UNAUTHORIZED).body(null);
}
```

### 前端登录页面（`Login.vue`）

```vue
<template>
  <div class="login-container">
    <el-form :model="loginForm" :rules="loginRules" ref="loginForm">
      <el-form-item label="用户名" prop="username">
        <el-input v-model="loginForm.username"></el-input>
      </el-form-item>
      <el-form-item label="密码" prop="password">
        <el-input type="password" v-model="loginForm.password"></el-input>
      </el-form-item>
      <el-form-item>
        <el-button type="primary" @click="submitLogin">登录</el-button>
      </el-form-item>
    </el-form>
  </div>
</template>

<script>
export default {
  data() {
    return {
      loginForm: {
        username: '',
        password: ''
      },
      loginRules: {
        username: [{ required: true, message: '请输入用户名' }],
        password: [{ required: true, message: '请输入密码' }]
      }
    }
  },
  methods: {
    submitLogin() {
      this.$refs.loginForm.validate(valid => {
        if (valid) {
          this.$http.post('/api/login', this.loginForm).then(res => {
            localStorage.setItem('token', res.data.token)
            this.$router.push('/dashboard')
          })
        }
      })
    }
  }
}
</script>
```

---

## 📂 八、部署说明

### 1. 后端部署
- 导出为 WAR 包或使用 `mvn spring-boot:run`
- 部署到 Tomcat 或 Nginx
- 确保 `application.yml` 中数据库连接正确

### 2. 前端部署
- 执行 `npm run build`
- 将 `dist` 文件夹部署到 Nginx 静态资源目录

### 3. 数据库初始化
- 运行 `sql/scholarship.sql` 创建表结构
- 插入初始数据（如管理员账号）

---


