# 售后宝

> 私有部署的售后返修管理系统，适合电脑门店、维修服务商与售后团队。

本版本可直接使用全部功能。界面内置「打赏作者」入口，点击后显示「请作者喝杯咖啡」与赞赏码。

## 功能

- 登记收件、维保中心、送修上家、打印明细、返回录入、取件归档
- 序列号扫码、客户 / 产品 / 上家搜索、登记单号与日期排序
- Excel 导入导出、任意检索、超期提醒、数据备份与恢复
- 权限管理、操作日志、打印设置、保修查询与渠道报价
- 支持飞牛 NAS、Docker Compose、宝塔面板与裸机服务器部署

## 联系与打赏

```text
联系作者 QQ：43567555
```

页面「打赏作者」入口提示：

```text
请作者喝杯咖啡
```

## 快速部署

新建 `docker-compose.yml`：

```yaml
services:
  aftersale:
    image: xiaoluya/wuyou-aftersale:1.0.0@sha256:f28a4f4dea8fa25adac59b04f985f167931f70ee8f7eb01ff68542265ce90e66
    container_name: wuyou-aftersale
    restart: unless-stopped
    ports:
      - "3650:3650"
    volumes:
      - ./downloads:/app/data
      - ./backups:/app/backups
    environment:
      TZ: Asia/Shanghai
      PORT: "3650"
      DATA_DIR: /app/data
      BACKUP_DIR: /app/backups
      NODE_ENV: production
      WUYOU_ENABLE_YT: "0"
      SESSION_SECRET: ""
      BOOTSTRAP_ADMIN_USER: "admin"
      BOOTSTRAP_ADMIN_PASSWORD: "Admin@3650"
```

启动：

```bash
docker compose up -d
```

访问：

```text
http://设备IP:3650
```

## 飞牛 FPK

- `Shouhoubao-1.6.112-x86-Feiniu.fpk`：x86 / amd64 飞牛 NAS
- `Shouhoubao-1.6.112-arm-Feiniu.fpk`：ARM / aarch64 飞牛 NAS

## 数据

- 数据库与业务文件保存在应用数据目录；
- 备份、恢复均在本机完成；
- 飞牛 FPK 安装时由应用数据目录统一管理。

## Docker Hub

```text
xiaoluya/wuyou-aftersale:1.6.112
xiaoluya/wuyou-aftersale:1.0.0
xiaoluya/wuyou-aftersale:latest
```

当前 digest：

```text
sha256:f28a4f4dea8fa25adac59b04f985f167931f70ee8f7eb01ff68542265ce90e66
```

