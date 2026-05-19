# autoshare-7b4f3

一个高效便捷的本地汽车租赁与车队管理系统，支持客户在线租车和管理员车队调度管理。

## 运行环境与启动指南

### 1. 安装依赖
```bash
pip install -r requirements.txt
```

### 2. 数据库迁移
```bash
python autoshare.py makemigrations
python autoshare.py migrate
```

### 3. 创建管理员账号
```bash
python autoshare.py createsuperuser
```

### 4. 启动服务
```bash
python autoshare.py runserver
```

启动后，可通过浏览器访问以下地址：
- 系统首页：[http://127.0.0.1:8000/](http://127.0.0.1:8000/)
- 管理后台：[http://127.0.0.1:8000/admin](http://127.0.0.1:8000/admin)
