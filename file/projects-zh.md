---
layout: academic
page_class: projects-page
permalink: /file/projects-zh/index.html
title: Projects-zh
---

更新时间：2026/12/18 &nbsp;  [English Version (英文)](https://xuankeshi.github.io/projects/)

# 项目
<br>

## [SenseNova-Vision：视觉即统一多模态生成](https://arxiv.org/abs/2607.06560)

**SenseNova-Vision** 将不同的计算机视觉任务统一表述在多模态模型原生的文本与图像生成空间中。无需针对具体任务设计预测头，单一模型即可支持目标检测、OCR、关键点估计、图像分割、深度估计、表面法线预测、点图生成与相机位姿估计等任务。

**角色：** 核心贡献者 · ICLR 2027<br>
[论文](https://arxiv.org/abs/2607.06560) · [代码](https://github.com/OpenSenseNova/SenseNova-Vision)

<div align="center">
  <img src="/images/paper/sensenova-vision.webp" alt="SenseNova-Vision 模型概览">
</div>

<br>


## [ConsistCompose](https://opensensenova.github.io/ConsistCompose/)
我们提出 **ConsistCompose**：一种面向图像合成的全新统一多模态布局控制范式，将文本提示、参考内容与空间约束整合到单一模型中，有效解决多模态可控生成问题。

<div align=center>
  <img src = "https://xuankeshi.github.io/images/projects/consistcompose.jpg">
</div>

<br>

## VIMI: 可控人物视频生成
给定参考图,参考动作视频, 生成参考图的动画视频
<div align=center>
  <img src = "https://xuankeshi.github.io/images/projects/vimi.gif">
</div>

<br>

<div align=center>
  <video width="600" height="366" src="/images/projects/vimi.mp4" autoplay muted controls playsinline></video>
</div>

<br>


## [如影数字人](https://senseavatar.sensetime.com/) 

给定文本或音频，我们生成视音频同步的 2D 头像。说话时头部各部分看起来很自然，没有任何奇怪的嘴、牙齿和鼻子的动作.
同时, 我作为核心研发, 独立完成了
(a) 户外数字人
(b) [视频翻译(HeyGen竞品)](https://www.heygen.com/translate)
(c) 动态局部片段视频融合
(d) 端侧小模型

<div align=center>
  <video width="600" height="356" src="/images/projects/digitalhuman.mp4" autoplay muted controls playsinline></video>
</div>

<br>

我们使用了这项技术还原了商汤科技创始人汤晓鸥的脱口秀表演 
[完整视频链接](https://www.bilibili.com/video/BV1jF4m1L7rk/?spm_id_from=333.337.search-card.all.click)

<div align=center>
  <img src = "https://xuankeshi.github.io/images/projects/txo2.gif">
</div>

<div align=center>
  人生也是一样, 向前看, 别回头!
</div>

<br>

## 猎壶者

提出了一种跨相机多目标冰壶跟踪系统，称为[CurlingHunter](https://spj.science.org/doi/full/10.34133/2022/9805054)，可实际应用于实际冰壶比赛(由于冰壶比赛的规定，冰壶上不能添加任何辅助设备，因此只能采用机器视觉等非接触式测量方法),CurlingHunter 解决了这些问题：

1. 在遮挡较多的超大空间环境下，通过远视距离（>20m）准确捕捉相对较小的冰壶；
2. 大场景图像畸变校正；
3. 遮挡问题，干扰跟踪和准确度，冰壶在比赛中很容易被运动员擦冰、其他人或物体遮挡；
4. 因为冰壶具有相同的外观特征，导致多枚冰壶的跟踪和重新识别问题；

<div align=right>
  <img src = "https://xuankeshi.github.io/images/projects/curlinghunter.png">
</div>

<br>
**作为第一个应用于冰壶比赛**的系统，**CurlingHunter**在**2022年北京冬奥会**冰壶赛和**2022年北京冬残奥会**冰壶赛上展现了出色的表现。尽管我们专注于冰壶运动，但我们的系统可以轻松转移到其他运动中。
<br>


## Avatar 头部姿态估计

该项目估计视频中的人物头部姿态，保证avatar姿态平稳连续

<div align=center>
  <img src = "https://xuankeshi.github.io/images/projects/pose_estimation.gif">
</div>

<br>

## Avatar 自动创建和 Blendshape 生成

Avatar自动捏脸并自动生成blendshape。请注意，对模型的拓扑没有要求

<!-- <div align=center>
<iframe width="768" height="512" src="/images/projects/avatar_boy.mp4" frameborder="0" allowfullscreen> </iframe>
</div> -->

<!-- <div align=center>
  <iframe width="600" height="400" src="/images/projects/avatar_girl.mp4" frameborder="0" allowfullscreen> </iframe>
</div> -->

<div align=center>
  <img src = "https://xuankeshi.github.io/images/projects/avatar_girl.gif">
</div>

<br>

<div align=center>
  <img src = "https://xuankeshi.github.io/images/projects/avatar_boy.gif">
</div>

<!-- <div align=center>
  <img src = "https://xuankeshi.github.io/images/projects/avatar_hanmeimei_girl.gif">
</div> -->

<br>

视频驱动生成的形象． 请注意，blendshape动画无任何穿模现象
<div align=center>
<video width="600" height="265" src="/images/projects/blendshape.mp4" autoplay muted controls playsinline></video>
</div>

<br>


## 人像风格化

该项目将给定的图像转换为十几种不同的风格，同时保留输入者的特征：素描、美国漫画、漫画、油画、CG风格、迪士尼风格等。

<div align=right>
  <img src = "https://xuankeshi.github.io/images/projects/face_style1.jpg">
</div>

<div align=right>
  <img src = "https://xuankeshi.github.io/images/projects/face_style2.jpeg">
</div>

<br>

## 3D人脸卡通化

该项目将给定图像转换为3D版本卡通形象

<div align=right>
  <img src = "https://xuankeshi.github.io/images/projects/3d_cartoon.png">
</div>

<br>


## 3D人脸重建

单张照片3D人脸重建。
<div align=right>
  <img src = "https://xuankeshi.github.io/images/projects/3dface.png">
</div>

<br> 我用这种技术模拟了我外婆的人像。

<div align=right>
  <img src = "https://xuankeshi.github.io/images/projects/grandma.gif">
</div>

<br>


## 深度相机人体深度补全

一种基于人体深度补全的AR特效 

<div align=center>
  <img src = "https://xuankeshi.github.io/images/projects/tof_ar.gif">
  <!-- <iframe width="600" height="225"  src="/images/projects/tof_ar.mp4" frameborder="0" allowfullscreen> </iframe> -->
</div>

<br>

## 三维视觉及机器人技术

这个项目是关于物体六自由度估计和机器人操作的。这个项目已经过去太久了，所以我只选择了一些残存的图片。
<br>

1. 关于点分割和物体姿态估计的一些东西。

<br>

<div align=center>
  <img src = "https://xuankeshi.github.io/images/projects/vccs1.jpg">
</div>

<div align=center>
  <img src = "https://xuankeshi.github.io/images/projects/vccs2.jpg">
</div>

<div align=center>
  <img src = "https://xuankeshi.github.io/images/projects/ppf.jpg">
</div>

<br>

2. 关于机器人技术和运动规划的一些内容

<br>

<div align=center>
  <img src = "https://xuankeshi.github.io/images/projects/robotics.jpg">
</div>

<br>

<div align=center >
  <img src = "https://xuankeshi.github.io/images/projects/manipulation.gif">
  <!-- <iframe width="600" height="326" src="/images/projects/manipulation.mp4" frameborder="0" allowfullscreen> </iframe> -->
</div>

<br>
