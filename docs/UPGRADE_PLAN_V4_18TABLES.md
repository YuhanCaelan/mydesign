# SmartMedical V4 升级设计方案（18 表极简化重构与全栈升级）

> 日期：2026-12-11
> 目标：在不损失核心医疗业务功能与多角色权限隔离能力的前提下，将数据库表从现有 **29 张**极简化重构至 **18 张高内聚核心表**，并同步完成后端权限收口、前端多角色/岗位隔离、表格精简与视觉美化升级。

---

## 一、数据库极简重构方案（29 张 → 18 张表）

### 1. 现状痛点总结
1. **身份与组织字段杂糅**：`User` 表直接堆砌 `station`、`ward`（自由文本）、`department`，而 `DoctorProfile` 又存了 `department` + `departments` 双源科室；护士/事务员无独立档案，缺少统一人员隔离模型。
2. **计费外键膨胀**：`BillingRecord` 同时挂了 6 个可空外键（`appointment`、`prescription`、`examination`、`procedure`、`admission`、`inpatient_admission`），语义重复且违背范式。
3. **同类业务单据割裂重复**：`ExaminationItem/Order` 与 `ProcedureItem/Order` 字段重合度超 85%，且 `ExaminationReport`、`ReportShareToken`、`MedicalFile` 形成多张 1:1 / 轻量碎片表。
4. **住院与退费存在冗余及缺口**：`discharge_summary` 在 `InpatientAdmission` 与 `InpatientRecord` 重复定义；缺少数据库级一床一住唯一约束；`RefundRecord.status` 仅含 `DONE`，缺少审批流状态。
5. **未启用冗余表**：`AIService` / `AIAnalysisTask` 处于长期禁用且 0 任务状态。

### 2. 重构后的 18 张核心表清单与映射

| 序号 | 所属域 | 新表名 | 原表映射 / 合并策略 | 关键字段、约束与设计说明 |
|---:|---|---|---|---|
| 1 | **身份与组织 (4)** | `User` | 精简原 `User` | 仅保留认证与基础身份字段（`username`, `password`, `role`, `phone`, `avatar`, `is_active` 等）；**原样保留现有 19 个示例用户账号与密码哈希** |
| 2 | | `Department` | 原 `Department` | 医院科室主表（`name` 唯一、`description`、`status`） |
| 3 | | `StaffProfile` | **合并** `DoctorProfile` + 护士/事务员档案 | 统一承载全院内部人员（`doctor`/`nurse`/`staff`）：`user`(1:1)、`staff_no`（`D`/`N`/`S` 前缀）、主科室 `department`、兼职科室 `departments`(M2M)、负责病区 `ward_name`、岗位 `station`、职称/擅长/简介、`is_available` |
| 4 | | `PatientProfile` | 原 `PatientProfile` | 患者健康档案（`patient_no`、性别、出生日期、血型、地址、过敏史、既往史、紧急联系人） |
| 5 | **门诊与病历 (4)** | `AppointmentSlot` | **合并** `DoctorSchedule` + `AppointmentSlot` | 直接承载 `(doctor, date, start_time, end_time, status, batch_no)`，按 `(doctor, date, start_time)` 建唯一约束，挂号查询减少一次 Join |
| 6 | | `Appointment` | 原 `Appointment` | 门诊/急诊挂号单，新增 `visit_date` 索引字段；保留活跃号源部分唯一约束防超卖 |
| 7 | | `MedicalRecord` | **合并** `MedicalRecord` + `MedicalRecordCorrection` | 新增 `version` 与 `is_locked`；已确认病历的更正说明以只追加结构化 JSON `corrections` 存储，底层 `save()` 禁止覆盖正文 |
| 8 | | `RecordTemplate` | 原 `RecordTemplate` | 门诊病历模板，支持 `scope`（全院/科室/个人）与前端变量占位替换 |
| 9 | **药房与处方 (3)** | `Medicine` | 原 `Medicine` | 药品目录与实时库存（`name` + `specification` 唯一） |
| 10 | | `MedicineStockMovement` | 原 `MedicineStockMovement` | 入库/人工调整/处方发药扣库存流水，强外键关联 `Medicine` 与 `Prescription` |
| 11 | | `Prescription` | **合并** `Prescription` + `PrescriptionItem` | 处方药品明细以结构化 JSON `items` 存储（含 `medicine_id`、用法用量、数量、开具单价快照）；发药强校验 `Medicine` 库存并写入流水 |
| 12 | **统一医技处置 (2)** | `ClinicalServiceItem` | **合并** `ExaminationItem` + `ProcedureItem` | 统一诊疗项目目录，按 `service_type` 区分检验/影像/功能检查/治疗/护理/手术 |
| 13 | | `ClinicalOrder` | **合并** `ExaminationOrder` + `ProcedureOrder` + `ExaminationReport` + `ReportShareToken` + `MedicalFile` | 统一门诊/住院医技与处置单；1:1 报告正文（`report_findings`/`report_conclusion`/`report_status`/`published_at`）、安全分享令牌（`share_token`/`share_expires_at`/`share_revoked`/`share_access_count`）及附件元数据 `attachments` JSON 全部内聚单表 |
| 14 | **住院与护理 (3)** | `WardBed` | 原 `WardBed` | 科室病区床位表（`(department, ward_name, bed_no)` 联合唯一） |
| 15 | | `InpatientAdmission` | **合并** `InpatientAdmission` + `InpatientRecord` | 住院主表与住院病志合并，消除重复的 `discharge_summary`；**新增数据库部分唯一约束**保证同一床位同时仅允许 1 条 `admitted` 记录 |
| 16 | | `InpatientOrder` | 原 `InpatientOrder` | 住院长期/临时医嘱，支持医师下达与护士执行打卡回写 |
| 17 | **财务与审计 (2)** | `BillingRecord` | **合并** `BillingRecord` + `RefundRecord` | 6 个冗余业务外键收口为 `source_type` + `source_id`（联合唯一防重复计费），仅保留 `patient` 与可选 `admission`（住院费用归集）；内置完整退费审批流字段（`refund_status`: `none`/`pending`/`approved`/`rejected`/`done`） |
| 18 | | `AuditLog` | 原 `AuditLog` | 全院关键业务与越权访问审计日志（新增 `role`、`ip_address` 索引） |

> **移除的 2 张未启用表**：`AIService`、`AIAnalysisTask`。
> **精简结果**：原 29 张表 → 现 **18 张表**（减少 11 张，压缩率 38%）。

### 3. 数据迁移与账号无损保留策略
1. 备份现有 SQLite 数据库与媒体目录；
2. 导出原 19 个示例账号（`admin`、`doctor`~`doctor6`、`patient`~`patient12`）的加密 `password` 哈希与角色权限；
3. 按 18 表模型重建干净 migrations；
4. 升级 `seed_smartmedical.py` 重建演示数据，并**将原 19 个用户的加密密码哈希原样写回**，确保登录凭据与历史环境完全一致。

---

## 二、权限处理与数据隔离升级（RBAC + ABAC 四级隔离）

### 1. 后端统一权限与数据范围策略
所有业务 ViewSet 强制通过统一 `scope_queryset(user, qs)` 进行数据域隔离：
- **管理员 (`admin`)**：全院配置、人员、资源与运营统计；禁止直接篡改已确认病历正文。
- **医师 (`doctor`)**：仅访问本人有接诊/主管关系的患者、病历、处方、医技单与住院记录。
- **护士 (`nurse`)**：严格隔离至 `StaffProfile` 所属**科室 + 病区**的在院患者、床位与医嘱执行。
- **事务员 (`staff`) 按 5 大岗位硬隔离**：
  - `schedule`（排班岗）：仅排班与号源管理，不可读写病历/处方/账单；
  - `admission`（住院处）：仅出入院登记与床位分配，屏蔽病历正文；
  - `cashier`（收费处）：仅账单收费、退费审核与财务统计，患者敏感病史脱敏；
  - `pharmacy`（药房）：仅已缴费待发处方与药品库存；
  - `execution`（医技执行）：仅本科室待执行 `ClinicalOrder` 与报告上传发布。
- **患者 (`patient`)**：严格限定 `patient.user == request.user`，越权访问返回 `403` 并写入 `AuditLog`。

### 2. 前端多角色与岗位隔离
- 扩展 `UserRole = 'admin' | 'doctor' | 'nurse' | 'staff' | 'patient'`，并在 `SessionUser` 中接入 `station`、`department`、`ward_name`。
- 重构动态菜单与 `router.beforeEach` 路由守卫，按角色与岗位精准分配工作区，越权访问统一拦截至 `/403` 页面。
- 新增细粒度权限工具 `usePermission()`，统一控制页面内所有操作按钮的可见性与禁用态。

---

## 三、前端表格精简重构（主表 ≤ 6 列 + 右侧详情抽屉）

统一所有业务列表页规范：**主表 ≤ 6 列 + 右侧详情抽屉 (`el-drawer`) + 顶部一体化搜索与状态分段筛选栏**。

| 业务模块 | 原列数 | 精简后主表列（≤ 6 列） | 下沉至详情抽屉的内容 |
|---|---:|---|---|
| **人员与用户** | 12~13 列 | 姓名/工号、角色/岗位、科室/病区、联系方式、状态、操作 | 个人简介、紧急联系人、过敏/既往史、权限详情 |
| **门诊挂号** | 8 列 | 挂号单号/时间、患者、科室/医师、就诊类型、状态、操作 | 主诉、分诊级别、状态时间轴、快捷进入接诊 |
| **住院管理** | 12 列 | 住院号/入院日、患者、病区/床位、主管医师、状态/天数、操作 | 入院诊断、病程与出院小结、费用预估、医嘱入口 |
| **医技与处置** | 8 列 | 单号/类型、患者、项目名称、执行科室、状态、操作 | 临床说明、检查报告正文、附件预览、分享链接 |
| **费用与退费** | 10 列 | 账单号/时间、患者、费用类别/摘要、金额、状态、操作 | 关联业务单详情、支付信息、退费申请与审批流水 |
| **病历与处方** | 7 列 | 编号/日期、患者、诊断/药品摘要、医师、状态、操作 | 完整病历六要素、订正记录、处方明细与发药流水 |

---

## 四、功能提升与前端视觉美化

### 1. 核心功能补齐
- **医师接诊台**：病历模板一键填充（支持变量替换）、统一医技/处置开单、已确认病历规范订正。
- **护理与岗位工作台**：护士病区长/临医嘱执行台、药房待发药队列、收费退费审批台、医技执行与报告发布台。
- **患者端闭环**：检查报告带有效期/可撤销安全分享链接、在线退费申请与进度追踪。

### 2. 视觉体系升级
- 清除 `frontend/src/style.css` 中重复的两套 `:root` 主题冲突与冗余 `!important`。
- 统一为 **现代临床医疗视觉体系**（低饱和医疗青蓝主色 + 柔和浅灰画布），将 `50px` 胶囊按钮规范为稳重的 `8px` 圆角。
- 统一表格行高密度、轻描边卡片与抽屉质感、ECharts 图表配色、空状态与骨架屏加载态。

---

## 五、分阶段实施与验证路线图

1. **Phase 1（数据库 18 表重构与迁移）**：重写 `healthcare/models.py`、重新生成 migrations、升级 `serializers.py` / `services.py` / `seed_smartmedical.py`，保留 19 个示例账号密码并跑通数据校验。
2. **Phase 2（后端权限隔离与接口升级）**：完成 5 角色 + 5 岗位的数据隔离策略与新增接口，编写跨角色越权自动化测试用例并全部通过。
3. **Phase 3（前端架构、权限与表格精简）**：落地新视觉规范、多角色/岗位动态路由与 `/403` 页，完成核心表格 ≤ 6 列 + 详情抽屉重构。
4. **Phase 4（新功能接入与全量验证）**：接入模板、统一医技、退费审批、报告分享与护理/岗位台，通过 `vue-tsc -b && vite build`、Django 测试及本地联调验证后再部署上线。
