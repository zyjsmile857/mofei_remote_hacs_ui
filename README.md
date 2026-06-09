# Mofei Remote Card

用于 Home Assistant Lovelace 的自定义遥控器卡片，适配墨菲中控场景、影音、设施和 KTV 页面。

## 功能

- 内置分页切换，不依赖额外 `input_select`
- 支持场景页长按重命名
- 支持影音页、设施页、KTV 页定制布局
- 可配合 `mofei_mqtt_bridge` 集成直接发送控制命令

## 安装

### HACS（推荐）

1. 在 HACS 中搜索 `Mofei Remote Card`
2. 安装后刷新浏览器

### 手动安装

将 `mofei-remote-card.js` 复制到 Home Assistant 的 `www/community/mofei_remote_hacs_ui/` 目录下。

## 使用

在 Lovelace 原始配置中添加：

```yaml
type: custom:mofei-remote-card
title: 智能中控
```

## 依赖

建议搭配 `mofei_mqtt_bridge` 集成使用，这样卡片按钮可以直接映射到 MQTT 控制命令。
