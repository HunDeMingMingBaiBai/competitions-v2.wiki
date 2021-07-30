Welcome to the competitions-v2 wiki!

# 功能介绍
## 首页
* 比赛列表
* codabench简介（静态）
* 在线比赛信息统计

## 比赛详情页
包括比赛简介、比赛进行阶段，比赛提交列表、分数排行、比赛论坛


## 导航菜单栏
* benchmarks
 * Management
 * Public
* Resource
* Queue Management
* 账号权限

### Management
用于管理员创建比赛，包括比赛介绍、比赛环境、比赛说明和须知、比赛阶段、比赛排行等。
也可以通过上传文件的方式创建比赛。

通过文件上传创建比赛，包括三个接口：
1. 上传zip，后端创建url
2. 把字节上传到腾讯云，即后端返回的url
3. 上传成功后再告诉后端

### Public
展示比赛的列表

### resource
管理比赛资源，包括比赛所需数据集、程序文件等。

### Queue Manager
管理比赛资源优先级分配


