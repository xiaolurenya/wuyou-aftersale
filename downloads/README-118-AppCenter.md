# 售后宝 1.6.118 应用中心提交说明

## 用途
此包用于提交飞牛开发者后台 / 应用中心审核发布，审核通过后用户从「应用中心 → 售后宝 → 更新」覆盖安装 117。
**本地手动安装 fpk 不能覆盖应用中心版本**（fnOS 的 canUpgrade 来源校验会拦截），不要把本包发给用户做手动覆盖。

## 版本
- 应用版本：1.6.118
- 包名：com.xiaolurenya.shouhoubao
- 平台：all（单包，镜像 manifest 支持 linux/amd64 + linux/arm64）
- 入口：com.xiaolurenya.shouhoubao.m
- 开发者证书：dev_86f885a9b8（与 117 同一张）

## 本次修复
1. 首次安装教程弹窗白底浅字改为深色高对比。
2. 空库数据大屏圆环不再显示「1 总登记」。

## 镜像
xiaoluya/shouhoubao:1.0.0@sha256:0b0e8d699f5d1ed30729ddf5a328f54d8549d6058579ade515d5dcf259322c06
该 digest 是双架构 manifest list：amd64 / arm64 均为 1.6.118 修复内容。

## 审核安全
FPK compose 不挂载 /var/run/docker.sock；仅挂载应用 data 与 backups 目录。
