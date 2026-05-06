# 合成生物学工艺转移与CDMO管理系统 — 开发计划

## 系统概述
基于三份需求文件（产品文档V2、字段对照表、ER图）构建一站式合成生物学CDMO管理平台。

## 技术栈
- **前端**: React + TypeScript + Tailwind CSS + shadcn/ui
- **后端**: 模拟API层（localStorage + 内存数据库），支持数据持久化
- **架构**: 单页应用(SPA)，模块化路由

## 开发阶段

### Stage 1 — 基础架构搭建
- 初始化React项目（Vite + TypeScript + Tailwind + shadcn/ui）
- 配置路由系统（7大模块路由）
- 搭建全局布局（侧边栏导航、顶部栏、面包屑）
- 实现基础数据模块（数据字典、供应商、组织架构）
- 实现权限管理模块（用户、角色、权限、登录）
- **交付**: 可运行的基础框架 + 基础数据/权限模块

### Stage 2 — 核心模块开发（管线 + 工艺包）
- 管线管理模块（Pipeline + PipelineHistory）
- 工艺包管理模块（ProcessPackage + 7个子模块：Process/DetectMethod/QualityStandard/BOM/Equipment/RawMaterial/Packaging）
- PipelinePkgRel关联表实现
- **交付**: 管线 + 工艺包完整CRUD

### Stage 3 — CDMO模块开发
- CDMO/工厂主表（CDMOFactory）
- 7个能力维度子模块（Equipment/Certification/Instrument/IPProtection/Qualification/Energy/Personnel）
- 合作历史（CooperationHistory）
- 工厂档期与能源管理
- **交付**: CDMO完整CRUD + 能力评估

### Stage 4 — 计划排产 + 匹配模块
- 生产计划（ProductionPlan）
- 排产明细（PlanDetail）
- 生产进度跟踪（ProductionProgress）
- CDMO能力匹配（PkgCdmoMatch）
- 智能排产算法（考虑工艺周期、档期、能源余量）
- **交付**: 排产 + 匹配 + 进度跟踪

### Stage 5 — 公共功能 + 系统集成
- Excel导入导出
- 数据清空功能
- 数据同步/重新加载
- 全局搜索、仪表盘
- 联调测试、Bug修复
- **交付**: 完整可部署系统

### Stage 6 — 部署
- 构建生产版本
- 部署到生产环境
- **交付**: 线上可访问系统

## 数据模型（30+张表）
### 基础数据模块
DataDictionary, SupplierMaster, Organization

### 权限模块
SysUser, SysRole, SysUserRole, SysPermission, SysRolePermission

### 管线模块
Pipeline, PipelineHistory

### 工艺包模块
ProcessPackage, Process, DetectMethod, QualityStandard, BOM, Equipment, RawMaterial, Packaging

### CDMO模块
CDMOFactory, FactoryEquipment, FactoryCertification, FactoryInstrument, FactoryIPProtection, FactoryQualification, FactoryEnergy, CDMOPersonnel, CooperationHistory

### 排产模块
ProductionPlan, PlanDetail, ProductionProgress

### 关联表
PipelinePkgRel, PkgCdmoMatch

## 技能加载
- Stage 1~5: `vibecoding-webapp-swarm` (设计 + 开发)
- Stage 6: 直接部署
