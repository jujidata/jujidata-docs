---
title: "人脸采集"
description: "了解人脸采集模板的使用方式、字段配置和模板 XML。"
lead: "人脸采集模板将照片与表单信息保存到同一条采集记录中。"
date: 2026-12-14T09:00:00+08:00
lastmod: 2026-12-14T09:00:00+08:00
draft: false
weight: 1
layout: "single"
menu:
  sidebar_docs:
    parent: "采集模板使用"
params:
  seo:
    title: "人脸采集模板 | 据吉网 (Jujidata)"
    description: "据吉网人脸采集模板的表单预览、字段说明和 XML 配置示例。"
    keywords: ["人脸采集", "采集模板", "Camera", "数据采集", "据吉网"]
    canonical: "https://docs.jujidata.com/docs/collection-templates/face-collection/"
    robots: "index, follow"
---

## 模板预览

![人脸采集表单预览](./images/face-collection.png)

## 模板字段

| 字段 | 用途 |
| :--- | :--- |
| **照片** | 使用相机采集人脸图像，可启用人脸去重 |
| **被采人姓名** | 记录被采集人员姓名 |
| **手机号码** | 记录联系方式 |
| **年龄** | 记录年龄数值 |
| **性别** | 从模板配置的选项中选择 |

## 选择和配置模板

1. 在数据采集平台打开 **项目设置 → 模板设置**。
2. 点击 **浏览模版**，在模板列表中选择 **人脸采集**，再点击 **选择该模版继续编辑**。
3. 在 **可视化模版**中调整字段、显示名称、必填项和选项，或切换到 **代码模版**编辑 XML。
4. 核对右侧的表单预览后点击 **保存**。

> 人脸去重需要企业开通权限并有剩余额度。若企业未开通，在模板编辑器点击 **不启用查重** 后再保存。启用查重的相机字段可在 **常规设置**中调整自动拍照等选项。

## 模板配置

以下为模板库中人脸采集模板的 XML 配置。

```xml
<View>
  <Camera name="photo" dedup="face" required="true" target="image"/>
  <Textarea name="name" toName="photo" placeholder="姓名" alias="被采人姓名" maxSubmissions="1" required="true" />
  <Textarea name="phone" toName="photo" placeholder="手机号码" alias="手机号码" maxSubmissions="1" required="true" />
  <Number name="age" toName="photo" placeholder="年龄" alias="年龄" maxSubmissions="1" required="true" />
  <Choices name="gender" toName="photo" alias="性别" maxSubmissions="1" required="true">
    <Choice value="男"/>
    <Choice value="女"/>
  </Choices>
</View>
```

- `Camera` 提供相机输入，`dedup="face"` 开启人脸去重。只需普通拍照时，可移除该属性。
- `Textarea`、`Number` 和 `Choices` 分别用于录入文本、数值和选项。`alias` 控制显示名称，`required="true"` 将字段设为必填。
- 若需采集文件，可用 `File` 替换 `Camera`，并设置允许的格式和大小。每个项目最多配置一个媒体字段。

完整操作流程见[快速上手：数据采集](/docs/quick_guides/data-collection/)。
