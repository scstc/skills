# Skills

这里存放各种 Claude Code 技能（Skills），用于增强 AI 助手的各种能力。

## 可用技能

### docker-skill

Docker 容器操作工具，支持：

- 镜像操作：pull, build, tag, push, rmi, images
- 容器操作：run, start, stop, restart, rm, ps, logs, exec, inspect
- Docker Compose：up, down, ps, logs
- 网络和卷管理

使用方式：直接告诉 Claude 你想做什么 Docker 操作即可。

## 添加新技能

参考 [skill-creator](https://github.com/scstc/skills) 或使用 `/skill-creator` 命令创建新技能。
