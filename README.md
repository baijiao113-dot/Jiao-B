# 基于 RFM 模型的在线零售用户分析

## 项目简介
本项目基于 Online Retail 数据集，利用经典的 **RFM（Recency、Frequency、Monetary）模型** 对用户进行价值分析与客户分层，从而探索用户消费行为特征。
RFM 模型是数据分析与精准营销中常用的用户画像方法，可以帮助企业识别：

* 高价值用户
* 忠诚用户
* 潜在流失用户
* 低活跃用户等不同客户群体

---

## RFM 模型介绍

RFM 模型由三个指标组成：

* **Recency（最近消费时间）**
  用户距离最近一次消费有多久

* **Frequency（消费频率）**
  用户在一定时间内消费了多少次

* **Monetary（消费金额）**
  用户总消费金额是多少

通过对三个指标进行评分，可以实现客户分层与用户价值分析。

---

## 数据集来源

Online Retail Dataset

数据来源：

* Kaggle
* UCI Machine Learning Repository

---

## 项目主要内容

### 1. 数据预处理

* 缺失值处理
* 异常值处理
* 删除取消订单
* 数据清洗

### 2. 构建 RFM 指标

* 计算用户最近消费时间（R）
* 计算用户消费频率（F）
* 计算用户消费金额（M）

### 3. 用户分层

* 对 R、F、M 进行打分
* 构建用户分群

### 4. 数据可视化

* 用户分布分析
* RFM 分析结果展示
* 用户行为特征分析

---

## 使用技术

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Jupyter Notebook

---

## 项目链接

Kaggle Notebook：

https://www.kaggle.com/code/jiaobai/rfm-analysis-for-online-retail

---

## 项目意义

通过 RFM 分析，可以帮助企业：

* 提高用户留存率
* 实现精准营销
* 识别高价值客户
* 优化运营策略

---

## 作者
白姣姣
