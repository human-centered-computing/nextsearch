[English](README.md) · [Türkçe](README.tr.md) · [Deutsch](README.de.md) · [العربية](README.ar.md) · [Kurmancî](README.ku.md) · [Español](README.es.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

# NextSearch

> 此私有仓库以 Framework 规范为基础建立。实现、发布和运行就绪需分别评审。原始材料和历史保留在 Framework 中。
>
> [来源规范](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextSearch/README.md) · [规划和分析](https://github.com/human-centered-computing/nextroadmap/tree/main/NextSearch)

英文是文档的规范版本和默认语言。翻译不改动命令和路径。 [本地化政策](https://github.com/human-centered-computing/.github/blob/main/POLICIES.md#10-multilingual-and-universal-design).

## 相关仓库和模块

以下是设计参考，不代表已实现运行时集成。

- [NextSearch](https://github.com/human-centered-computing/nextsearch)
- [Framework 仓库目录](https://github.com/human-centered-computing/nextlife-framework/blob/main/README.md)
- [NextDocs](https://github.com/human-centered-computing/nextdocs)
- [来源规范](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextDocs/README.md)
- [NextStorage](https://github.com/human-centered-computing/nextstorage)
- [来源规范](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextStorage/README.md)
- [NextData](https://github.com/human-centered-computing/nextdata)
- [来源规范](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextData/README.md)
- [NextRole](https://github.com/human-centered-computing/nextrole)
- [来源规范](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextRole/README.md)

## 用途

NextLife 的跨模块搜索、索引和信息发现工作区，按权限提供结果。

## 拟议设计与验收标准

标明索引来源及更新时间，明确授权检查和多语言搜索方式，禁止未授权结果包含受限内容。

## 架构

与应用相关的配置、接口和集成在本仓库维护。公共开源 Core 组件应独立管理版本，通过中央 Core 目录引用，不应直接复制到本模块。 [Core 目录](https://github.com/human-centered-computing/nextlife-framework/blob/main/Core/README.md).

## 现有工作

个人 NextLife 仓库保留原有工作区，供之后评估和迁移参考。代码及配置尚未复制到这里。迁移之前须审查依赖项、许可证、隐私保护及凭据管理。 [NextSearch](https://github.com/muratdelen/NextLife/tree/main/apps/NextSearch).

**状态:** 目前仅有文档框架，本仓库尚未包含迁移后的应用实现。
