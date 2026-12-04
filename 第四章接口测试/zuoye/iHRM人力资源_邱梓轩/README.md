# iHRM 人力资源管理系统接口测试 — 实验报告

- **课程**：软件质量保证和测试
- **实验名称**：实验1 用 Postman 完成 iHRM 项目接口测试
- **姓名**：邱梓轩
- **班级**：24软件3班
- **实验日期**：2026-12-01

---

## 一、交付文件清单

| 文件 | 说明 |
|------|------|
| `iHRM人力资源接口用例.xlsx` | 设计的 8 条接口用例（登录2条 + 员工列表/增加/查询各2条） |
| `iHRM人力资源_邱梓轩.postman_collection.json` | Postman 集合（含 8 个请求及断言脚本） |
| `iHRM_Environment_qzx.postman_environment.json` | Postman 环境（base_url / token / emp_id / mobile） |
| `iHRM人力资源管理系统测试报告.html` | newman 生成的 HTML 测试报告 |
| `screenshots/` | 本报告引用的全部截图（按「题号.序号_内容」命名） |

接口地址：`https://ihrm-java.itheima.net`（必须用 https，http 会 308 重定向）。

---

## 二、接口用例概览（共 8 条）

| 模块 | 用例 | 预期 |
|------|------|------|
| 登录 | 登录成功 | code=10000，success=true |
| 登录 | 登录失败（用户名/密码错误） | code=20001，success=false |
| 员工列表 | 查询列表成功 | code=10000 |
| 员工列表 | 查询列表失败（缺少必填参数） | code=99999 |
| 增加员工 | 添加员工成功 | code=10000 |
| 增加员工 | 添加员工失败（缺少手机号） | code=99999 |
| 查询员工 | 查询员工成功 | code=10000 |
| 查询员工 | 查询员工失败（设置错误参数） | code=99999 |

---

## 三、实验截图

> 截图均为 Postman 网页版 / newman 报告中的真实操作画面，按作业提交项分问编号。

### 第 1 问　集合与环境准备

Postman 中创建的集合 `iHRM人力资源_邱梓轩`、环境 `iHRM_Environment_qzx` 整体截图：

![1.1 集合与环境整体截图](screenshots/1.1_集合与环境整体截图.jpg)

---

### 第 2 问　接口用例执行结果（8 条 Test Results）

**登录模块：**

![2.1 登录成功](screenshots/2.1_登录成功.jpg)

![2.2 登录失败](screenshots/2.2_登录失败.jpg)

**员工管理模块 — 员工列表：**

![2.3 查询员工列表成功](screenshots/2.3_查询员工列表成功.jpg)

![2.4 查询员工列表失败](screenshots/2.4_查询员工列表失败.jpg)

**员工管理模块 — 增加员工：**

![2.5 添加员工成功](screenshots/2.5_添加员工成功.jpg)

![2.6 添加员工失败](screenshots/2.6_添加员工失败.jpg)

**员工管理模块 — 查询员工：**

![2.7 查询员工成功](screenshots/2.7_查询员工成功.jpg)

![2.8 查询员工失败](screenshots/2.8_查询员工失败.jpg)

---

### 第 3 问　问题与解决过程

**问题**：员工列表请求未关联 token，导致请求失败。

**复现**：将环境中的 `token` 变量值清空，模拟「未关联 token」的场景：

![3.1 问题复现_token变量已清空](screenshots/3.1_问题复现_token变量已清空.jpg)

**现象**：再次发送员工列表请求，返回 `401 Unauthorized`，Postman 的 AI 面板也诊断出「token 变量缺失或无效」，Test Results 脚本报错：

![3.2 问题现象_请求401未授权](screenshots/3.2_问题现象_请求401未授权.jpg)

**解决过程**：先运行登录请求获取 token，集合的测试脚本会自动把 token 写入环境变量，再发送员工列表请求即恢复正常：

![3.3 问题解决_重新登录关联token后成功](screenshots/3.3_问题解决_重新登录关联token后成功.jpg)

**小结**：同一集合在 Postman 界面中能正常发送，但缺少 token 时服务端返回 401。根因是请求头 `Authorization: {{token}}` 依赖环境变量，必须先执行登录请求把 token 关联进环境，后续请求才能通过鉴权。

---

### 第 4 问　newman 测试报告

使用 newman 运行集合并通过 htmlextra 生成 HTML 报告，运行结果：**8 个请求 / 32 个断言全部通过，0 失败**。

![4.1 newman测试报告_汇总概览](screenshots/4.1_newman测试报告_汇总概览.jpg)

![4.2 newman测试报告_断言与环境信息](screenshots/4.2_newman测试报告_断言与环境信息.jpg)

![4.3 newman测试报告_执行汇总表](screenshots/4.3_newman测试报告_执行汇总表.jpg)

---

### 第 5 问　提交成功截图

用例文件、Postman 集合与环境、newman 测试报告和实验报告已提交到远程仓库（GitHub），提交记录如下：

![5.1 提交成功_GitHub提交记录](screenshots/5.1_提交成功_GitHub提交记录.png)





