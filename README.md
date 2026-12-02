# 售后宝
> 私有部署的售后返修管理系统，适合电脑门店、维修服务商与售后团队。
本版本可直接使用全部功能。界面内置「打赏作者」入口，点击后显示「请作者喝杯咖啡」与赞赏码。
## 快速部署
新建 `docker-compose.yml`：
```yaml
services:
  aftersale:
    image: xiaoluya/wuyou-aftersale:1.0.0@sha256:342d0194e3568985d23315b6938d6babb9a78212cf8f2773f45ecc00a84f3795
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
访问：`http://设备IP:3650`
## 飞牛 FPK
- `Shouhoubao-1.6.116-x86-Feiniu.fpk`：x86 / amd64 飞牛 NAS
- `Shouhoubao-1.6.116-arm-Feiniu.fpk`：ARM / aarch64 飞牛 NAS
## 联系与打赏
```text
联系作者 QQ：435675554
```
页面「打赏作者」入口提示：请作者喝杯咖啡。
## Docker Hub
```text
xiaoluya/wuyou-aftersale:1.6.116
xiaoluya/wuyou-aftersale:1.0.0
xiaoluya/wuyou-aftersale:latest
```
当前 digest：

```text
sha256:342d0194e3568985d23315b6938d6babb9a78212cf8f2773f45ecc00a84f3795
```

