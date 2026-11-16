# SML

<p align="center">
  <strong>SML 官方展示页</strong><br />
  用于展示 SML-APP 的核心功能、界面风格与下载入口。
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/License-GPL_v3-blue.svg?style=for-the-badge" alt="License: GPL v3" />
</p>

## 项目定位

本仓库是 SML-APP 的官网 / 展示页仓库，不承载主应用功能开发。

SML-APP 主应用仓库：

- <https://github.com/Frrrrrranz/SML-APP>

## 展示内容

- SML-APP 的产品介绍与核心功能概览
- 乐谱管理、录音管理、云端同步等主要能力展示
- 应用界面截图、视觉风格与品牌信息
- GitHub Releases 下载入口与仓库跳转

## 关于 SML-APP

SML-APP 是一个以乐谱与录音管理为核心的应用，支持 Windows 桌面端与 Android。

核心能力包括：

- 上传 PDF 乐谱，也支持上传多张乐谱图片并自动合成为可下载 PDF
- 乐谱图片支持追加、排序后再合成，方便整理扫描页顺序
- 支持更个人化的录音资料管理，可上传练习录音文件，也可保存自己喜欢的演奏版本
- 录音文件支持常见格式，如 `mp3`、`mp4`、`flac`、`wav`、`m4a`、`aac`
- 支持本地离线使用，也支持云端资源浏览与同步

## 仓库边界

本仓库以展示站前端为主。应用后端、数据库 schema 与 AI 函数由 [SML-APP](https://github.com/Frrrrrranz/SML-APP) 维护。

现有 Supabase 保活工作流仍在本仓库运行；在迁移到主应用仓库并确认新任务正常运行前保留它。

## 本地运行

```bash
npm ci
npm run dev
```

## 相关仓库

- 主应用仓库：<https://github.com/Frrrrrranz/SML-APP>
- 展示站仓库：<https://github.com/Frrrrrranz/SML-SheetMusicLibrary>

## 协议

本项目基于 [GPL-3.0](LICENSE) 开源。

