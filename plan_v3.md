# V3升级计划 — 合成生物学CDMO管理系统

## 当前系统状态（V2已部署）
- 7大模块：管线/工艺包/CDMO/排产/权限/基础数据/公共功能
- 30+张表已实现，完整的CRUD和路由

## V3核心变更分析

### 已具备（V2已实现，V3延续确认）
- ✅ Pipeline-PkgRel关联表（多对多）
- ✅ Equipment移除"设备来源"
- ✅ BOM/原料/包材供应商改为外键关联SupplierMaster
- ✅ FactoryEnergy, CDMOPersonnel, DataDictionary, SupplierMaster, Organization表
- ✅ 权限模块（SysUser/SysRole/SysPermission等）
- ✅ PkgCdmoMatch能源+人员维度
- ✅ PlanDetail vs ProductionProgress分工

### V3真正需要新增/升级的内容

#### 1. PackageAttachment（工艺包附件管理中心）— V3 #18
- **新增表**：attachment_id, package_code, package_version, attachment_name, attachment_type, file_url, security_level, uploader, upload_time
- **UI**：工艺包详情页新增"附件"Tab，支持上传/下载/密级控制
- **导入导出**：附件通过上传接口，不支持Excel导入

#### 2. 智能匹配引擎（2.5）— V3 #19 全新模块
- **独立页面**：/matching
- **功能**：输入工艺包 → 7维比对 → 匹配度计算 → TOP10推荐 → 雷达图对比 → 匹配报告
- **数据**：PkgCdmoMatch表已存在，需新增匹配计算UI
- **新增组件**：MatchingEngine页面、MatchResult展示、RadarChart对比

#### 3. 仪表盘与工作台升级（2.6）— V3 #20 重大升级
- **匹配概览**：待匹配工艺包数、最近7天匹配TOP5、匹配失败预警、推荐待处理
- **我的待办**：按角色动态生成（工艺编制人/审核人/生产管理员/项目负责人/系统管理员）
- **系统动态**：PipelineHistory + ProductionProgress + 资质到期 + 能源预警聚合时间轴
- **路由**：保持/dashboard，大幅升级内容

#### 4. 全模块导入导出功能（2.9.1）— V3 #21 功能增强
- **33张表全部支持**：导入/导出/模板下载
- **导入校验**：外键存在性、枚举值合法性、JSON格式、日期范围、唯一性
- **实现方式**：在现有各列表页添加导入/导出/模板按钮 + 通用导入Modal

#### 5. 侧边栏导航更新
- 新增"智能匹配"导航项
- 路由更新

## 升级阶段

### Stage 1: PackageAttachment + 工艺包附件Tab
- 新增类型定义
- 新增mock数据和API
- 工艺包详情页新增"附件"Tab（含密级控制）

### Stage 2: 智能匹配引擎（独立模块）
- 新建MatchingPage
- 匹配触发UI（选择工艺包+版本）
- 7维比对逻辑实现
- 匹配度计算（含加分/减分项）
- TOP10结果展示（表格+进度条）
- 雷达图对比（2-3个CDMO）
- 匹配报告生成
- 历史匹配回溯

### Stage 3: 仪表盘全面升级
- 匹配概览区域
- 我的待办（按角色动态）
- 系统动态时间轴（聚合多数据源）
- 原KPI卡片保留+增强

### Stage 4: 全模块导入导出
- 通用导入组件（Excel解析+校验+结果报告）
- 通用导出组件（数据→Excel）
- 模板下载功能
- 为所有列表页添加导入/导出/模板按钮

### Stage 5: 导航更新 + 构建部署
- Sidebar新增"智能匹配"
- App.tsx路由更新
- 构建+部署

## 技术栈不变
React 19 + TypeScript + Tailwind + shadcn/ui + Vite
基于现有代码增量修改
