---
output:
  pdf_document: default
  html_document: default
---
# Used Car Sales Console | 汽车销售管理系统（SAG）

[English](#english) | [简体中文](#简体中文) | [繁體中文](#繁體中文)

## English

A staff-facing used-car sales console built with Flask and PostgreSQL. Salespeople can review stock and completed sales by make and model, find vehicle records, add listings, and record or clear sale details.

### Workflows

- **Sales summary** shows available and sold unit counts, the total value of sold vehicles, and the latest sale date for each make and model. Models with zero listings remain visible.
- **Search and drill-down** find records by make, model, buyer, or salesperson. A blank search shows the signed-in salesperson’s associated records. A link from the summary opens the selected model. Search and drill-down show available vehicles and sales within a rolling three-year window.
- **Listing and sale updates** add a vehicle as available. Recording a sale requires a buyer, a salesperson, and a valid sale date. Clearing all three fields returns the listing to available. Dates use `DD-MM-YYYY` in forms and on-screen results.

### Architecture and verification

Python and Flask handle requests and render HTML with Jinja. The `psycopg2` driver sends parameterized SQL to PostgreSQL, where related records and listing state are validated. Werkzeug verifies passwords against stored hashes, and Flask tracks the signed-in salesperson in a session. State-changing forms require a CSRF token.

The [technical overview](docs/technical-overview.md) contains diagrams for the application, data model, and salesperson workflow. Local verification passed 25 automated cases, including five integration tests against PostgreSQL 18.6 using synthetic records for sign-in, summary, search, listing creation, and sale updates. The intended runtime is a local demonstration.

### Source code availability

This repository presents the technical methodology, project architecture, and selected results. The full implementation is not publicly available but may be provided for technical review upon request, subject to applicable permissions.

The underlying database design was collaborative. Reuse and publication of the underlying materials are subject to applicable permissions.

---

## 简体中文

面向销售人员的二手车销售管理工具，使用 Flask 和 PostgreSQL 构建。销售人员可以按品牌和车型查看库存及已完成的销售，查找车辆记录，新增待售车辆，以及登记或清除销售资料。

### 操作流程

- **销售汇总**按品牌和车型显示待售数量、已售数量、已售车辆总金额以及最近一次销售日期。没有任何车辆记录的车型也会列出。
- **搜索与明细**支持按品牌、车型、买家或销售人员查找。搜索栏留空时显示当前登录销售人员关联的记录。从汇总可打开选定车型的明细。搜索和明细显示待售车辆及过去三年内售出的车辆。
- **新增车辆与更新销售**将新增车辆设为待售。登记销售需提供买家、销售人员和有效的销售日期。清除这三项资料会将车辆恢复为待售。表单和结果页面均使用 `DD-MM-YYYY` 日期格式。

### 架构与验证

Python 和 Flask 处理请求并通过 Jinja 渲染 HTML。`psycopg2` 驱动将参数化 SQL 发送给 PostgreSQL，由数据库验证关联记录和车辆销售状态。Werkzeug 使用存储的哈希验证密码，Flask 通过会话记录当前登录的销售人员。改变应用状态的表单需要 CSRF 令牌。

[技术概览](docs/technical-overview.md)提供应用架构图、数据模型图和销售人员操作流程图。本地验证通过 25 项自动化测试，其中 5 项在 PostgreSQL 18.6 上使用合成记录进行集成测试，覆盖登录、汇总、搜索、新增车辆和更新销售。应用面向本地演示。

### 源代码说明

本仓库主要展示项目技术方法、系统架构及部分实验成果。完整源代码暂不公开，在获得相关许可的情况下，可应请求提供技术审查。

原有数据库设计由多人协作完成。复用及发布原有资料须遵循适用的授权要求。

---

## 繁體中文

面向銷售人員的中古車銷售管理工具，使用 Flask 和 PostgreSQL 建置。銷售人員可以依品牌和車型查看庫存及已完成的銷售、查找車輛紀錄、新增待售車輛，以及登記或清除銷售資料。

### 操作流程

- **銷售摘要**依品牌和車型顯示待售數量、已售數量、已售車輛總金額，以及最近一次銷售日期。沒有任何車輛紀錄的車型也會列出。
- **搜尋與明細**支援依品牌、車型、買家或銷售人員查找。搜尋欄留空時會顯示目前登入銷售人員所關聯的紀錄。可從摘要開啟所選車型的明細。搜尋和明細會顯示待售車輛及過去三年內售出的車輛。
- **新增車輛與更新銷售**會將新增車輛設為待售。登記銷售須提供買家、銷售人員和有效的銷售日期。清除這三項資料會將車輛恢復為待售。表單和結果頁面均使用 `DD-MM-YYYY` 日期格式。

### 架構與驗證

Python 和 Flask 處理請求，並透過 Jinja 轉譯 HTML。`psycopg2` 驅動程式將參數化 SQL 送往 PostgreSQL，由資料庫驗證關聯紀錄和車輛銷售狀態。Werkzeug 使用已儲存的雜湊驗證密碼，Flask 透過工作階段記錄目前登入的銷售人員。變更應用程式狀態的表單需要 CSRF 權杖。

[技術概覽](docs/technical-overview.md)提供應用程式架構圖、資料模型圖和銷售人員操作流程圖。本機驗證通過 25 項自動化測試，其中 5 項在 PostgreSQL 18.6 上使用合成紀錄進行整合測試，涵蓋登入、摘要、搜尋、新增車輛和更新銷售。應用程式供本機示範使用。

### 原始碼說明

本儲存庫主要展示專案技術方法、系統架構及部分實驗成果。完整原始碼暫不公開，在取得相關授權的情況下，可應要求提供技術審查。

原有資料庫設計由多人協作完成。重複使用或發布原有資料須遵循適用的授權要求。
