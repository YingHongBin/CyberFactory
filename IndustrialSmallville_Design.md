# Industrial Smallville：基于 Manufacturing Ontology 的工业 Agent 仿真

> 本文是当前有效设计稿。核心口径以 `Manufacturing_Ontology_Registry.json`、`Manufacturing_Action_Contracts.md`、`Manufacturing_Scenario_Templates.md` 为准。
> Manufacturing Ontology 只描述制造业务世界中的对象、关系和可约束动作；Agent、消息、事件、记忆、审计、回放都属于运行态/仿真层，不进入制造业本体。

参考文件：

- [Manufacturing_Ontology_Registry.json](./Manufacturing_Ontology_Registry.json)
- [Manufacturing_Action_Contracts.md](./Manufacturing_Action_Contracts.md)
- [Manufacturing_Scenario_Templates.md](./Manufacturing_Scenario_Templates.md)
- [AdventureWorks_DataDictionary.md](./AdventureWorks_DataDictionary.md)
- [schema/AdventureWorks_Schema.md](./schema/AdventureWorks_Schema.md)

---

## 0. 当前结论

本项目不是直接把 AdventureWorks 原始表暴露给 Agent，也不是把 Agent 的运行数据做成本体对象。正确分层是：

| 层 | 内容 | 是否进入 Manufacturing Ontology |
|---|---|---|
| 业务本体层 | 客户、订单、产品、供应商、工单、工序、设备、库存位置、质量检验、不合格项、维修工单、角色等 | 是 |
| 业务关系层 | 订单包含明细、工单包含工序、产品存放在库位、员工拥有角色、设备关联维修工单等 | 是 |
| 业务动作层 | 创建销售订单、创建工单、检查库存、采购、收货、报工、排程、重排、设备状态更新、质检、不合格处理等 | 是 |
| 运行态层 | Agent、消息、事件、记忆、审计、回放、模拟时钟、场景实例 | 否 |
| 数据构造层 | 基于 AdventureWorks 事实补充设备、角色、排程、质量、维修、异常场景 | 否，作为实例数据进入对象/关系表或运行态表 |

当前有效本体规模：

| 类型 | 数量 |
|---|---:|
| Shared Property | 12 |
| Interface | 4 |
| Object | 18 |
| Link | 29 |
| Action | 14 |
| 场景模板 | 8 |

---

## 1. 设计原则

| 原则 | 说明 |
|---|---|
| 本体只表达业务事实 | `employee`、`role`、`machine`、`work_order` 是本体；`agent`、`message`、`memory`、`simulation_event` 不是本体 |
| Action 是唯一写入口 | Agent 不能直接改表，只能调用受约束的业务动作 |
| Link 服务于 Action | Action 的前置校验、权限校验、影响分析都依赖 Link |
| AdventureWorks 是底座，不是终点 | 复用销售、采购、生产、库存、BOM、员工等事实；补充运行态和制造仿真缺口 |
| 事件不改业务状态 | 事件只触发或描述情境，真正状态变化必须通过 Action |
| 审计和回放在运行态 | 每次动作调用都记录调用方、参数、读写对象、结果、错误和幂等键 |
| 记忆不是必需业务事实 | 记忆可用于 Agent 表现和复盘，但不能替代数据库查询结果 |

---

## 2. 分层架构

```text
┌──────────────────────────────────────────────────────────────┐
│                    仿真调度与场景生成层                       │
│  时钟 / 异常注入 / 场景实例 / Agent 调度 / 回放控制            │
└──────────────────────────────┬───────────────────────────────┘
                               │
┌──────────────────────────────▼───────────────────────────────┐
│                       Agent Runtime                           │
│  角色画像 / 当前任务 / 可选短期记忆 / 消息收件箱 / 决策循环     │
│  注意：Agent Runtime 不属于 Manufacturing Ontology             │
└──────────────────────────────┬───────────────────────────────┘
                               │
┌──────────────────────────────▼───────────────────────────────┐
│                         MCP 工具层                            │
│  只暴露 Manufacturing_Action_Contracts.md 中定义的业务动作      │
│  负责权限校验、参数校验、事务、审计、幂等、回放记录             │
└──────────────────────────────┬───────────────────────────────┘
                               │
┌──────────────────────────────▼───────────────────────────────┐
│                   Manufacturing Ontology 数据层                │
│  Object 实例 / Link 实例 / Link 属性 / Action 读写结果          │
└──────────────────────────────┬───────────────────────────────┘
                               │
┌──────────────────────────────▼───────────────────────────────┐
│                    AdventureWorks + 补充数据                   │
│  AdventureWorks 原始业务事实 + 构造的设备、排程、质量、维修数据 │
└──────────────────────────────────────────────────────────────┘
```

关键点：

- Manufacturing Ontology 不保存 `agent_memory`、`comms_message`、`simulation_event`。
- 运行态表可以引用本体对象，例如消息引用 `work_order_id`，审计引用 `action_api_name`。
- 业务状态只能由 Action 改变，例如设备故障场景必须调用 `machine_update_status`，而不是直接写一个“故障事件对象”。

---

## 3. Manufacturing Ontology 范围

### 3.1 Object

当前保留 18 个对象：

| Object | 业务含义 |
|---|---|
| `customer` | 下达销售订单的客户 |
| `sales_order` | 客户需求单据 |
| `sales_order_line` | 销售订单明细 |
| `product` | 可销售、可采购或可制造的产品 |
| `vendor` | 供应商 |
| `purchase_order` | 采购订单 |
| `purchase_order_line` | 采购订单明细 |
| `work_order` | 生产工单 |
| `operation` | 工单中的工序 |
| `machine` | 生产或维修涉及的设备资源 |
| `employee` | 企业员工，不是 Agent |
| `role` | 业务职责/权限角色 |
| `location` | 库位、工位或生产地点 |
| `production_schedule` | 生产排程版本 |
| `bom_component` | BOM 组件及用量 |
| `maintenance_work_order` | 维修/保养工单 |
| `quality_inspection` | 质量检验活动 |
| `nonconformance` | 不合格项 |

几个容易混淆的判断：

- `employee` 是本体对象，因为它是企业业务事实，会出现在创建订单、采购、报工、质检、维修等动作中。
- `role` 是本体对象，因为它表达业务职责，并通过 `employee_has_role` 服务于 Action 权限校验。
- `agent` 不是本体对象，因为它只是仿真执行者，可以绑定到某个 `employee` 和 `role`。
- `inventory_balance` 不是本体对象，库存数量是 `product_stored_at_location.quantity` 这个 Link 属性。
- `quality_result` 不是独立本体对象，检验结果是 `quality_inspection.result`，不合格处置用 `nonconformance`。
- `schedule_run` 不是本体对象，当前用 `production_schedule` 表达可业务引用的排程版本；求解器运行记录属于运行态。
- `simulation_event` 不是本体对象，事件只触发场景或记录回放，业务状态变化由 Action 完成。

### 3.2 Link

当前 29 个关系用于串起业务闭环：

| 类别 | Link |
|---|---|
| 销售需求 | `customer_places_sales_order`、`sales_order_has_line`、`sales_order_line_requests_product`、`employee_creates_sales_order`、`employee_owns_sales_order` |
| 采购供应 | `vendor_supplies_product`、`purchase_order_from_vendor`、`purchase_order_has_line`、`purchase_order_line_requests_product`、`employee_creates_purchase_order` |
| 生产执行 | `sales_order_drives_work_order`、`work_order_builds_product`、`work_order_has_operation`、`operation_runs_on_machine`、`operation_occurs_at_location`、`employee_reports_operation` |
| 库存/BOM | `product_stored_at_location`、`assembly_uses_bom_component`、`bom_component_requires_product` |
| 排程 | `production_schedule_schedules_operation` |
| 维修 | `machine_has_maintenance_work_order`、`employee_assigned_maintenance_work_order` |
| 质量 | `quality_inspection_for_operation`、`quality_inspection_for_product`、`employee_performs_quality_inspection`、`quality_inspection_finds_nonconformance`、`nonconformance_affects_work_order`、`nonconformance_affects_product` |
| 权限 | `employee_has_role` |

Link 的作用不是为了画图好看，而是直接服务 Action：

- `employee_has_role`：所有写动作的权限校验。
- `product_stored_at_location.quantity`：库存可用量、缺料判断、收货入库。
- `vendor_supplies_product`：采购动作校验供应商能否供货。
- `work_order_has_operation` + `operation_runs_on_machine`：设备故障影响分析。
- `production_schedule_schedules_operation`：重排动作的目标关系。
- `quality_inspection_finds_nonconformance`：检验失败到不合格项的闭环。

### 3.3 Action

当前 14 个动作是 Agent 可以调用的业务能力：

| Action | 作用 |
|---|---|
| `sales_create_sales_order` | 创建销售订单和明细 |
| `inventory_check_availability` | 计算产品或组件可用量/短缺量 |
| `production_create_work_order` | 创建生产工单和计划工序 |
| `production_create_schedule` | 创建生产排程 |
| `production_reschedule_operation` | 重排某道工序 |
| `procurement_create_purchase_order` | 创建采购订单 |
| `warehouse_receive_purchase_order` | 采购收货并更新库存 |
| `worker_report_operation_progress` | 上报工序进度 |
| `machine_update_status` | 更新设备运行状态 |
| `maintenance_create_work_order` | 创建设备维修/保养工单 |
| `maintenance_close_work_order` | 关闭维修工单并可更新设备状态 |
| `quality_create_inspection` | 创建质量检验 |
| `quality_record_inspection_result` | 记录检验结果 |
| `quality_create_nonconformance` | 创建不合格项 |

每个动作都必须具备：

- 参数 schema 校验。
- `employee_has_role` 权限校验。
- 前置条件校验。
- 事务内写入。
- 后置条件校验。
- 幂等键。
- 运行态审计记录。

---

## 4. 业务角色设计

业务角色用 `role` 对象表达，员工通过 `employee_has_role` 获得角色。Agent Runtime 可以把某个 Agent 绑定到某个 `employee`，但绑定关系属于运行态配置。

建议初始角色：

| 角色代码 | 典型员工职责 | 可调用动作 |
|---|---|---|
| `sales_representative` | 创建和维护客户需求 | `sales_create_sales_order` |
| `production_scheduler` | 基于需求创建工单 | `production_create_work_order` |
| `production_planner` | 创建排程、重排工序 | `production_create_schedule`、`production_reschedule_operation` |
| `production_worker` | 上报工序执行进度 | `worker_report_operation_progress` |
| `warehouse_operator` | 查库存、收货入库 | `inventory_check_availability`、`warehouse_receive_purchase_order` |
| `buyer` | 创建采购订单 | `procurement_create_purchase_order` |
| `maintenance_technician` | 设备状态、维修工单 | `machine_update_status`、`maintenance_create_work_order`、`maintenance_close_work_order` |
| `quality_inspector` | 质量检验和不合格处理 | `quality_create_inspection`、`quality_record_inspection_result`、`quality_create_nonconformance` |

角色可以多人拥有，一个员工也可以拥有多个角色。这样比“把 employee 改成 interface、把角色改成 object”更适合当前目标：`employee` 仍是可被动作引用的业务实体，`role` 则是权限和职责事实。

---

## 5. 运行态设计

以下表可以存在于系统中，但它们不是 Manufacturing Ontology 的 Object。

### 5.1 运行态表

| 表 | 用途 | 是否进入本体 |
|---|---|---|
| `runtime_agent` | Agent 实例、persona、绑定 employee/role | 否 |
| `runtime_message` | Agent/角色之间的消息 | 否 |
| `runtime_event` | 场景触发、动作完成、异常注入等事件 | 否 |
| `runtime_audit_log` | 动作调用审计 | 否 |
| `runtime_action_replay` | 动作输入输出快照，用于回放 | 否 |
| `runtime_world_clock` | 仿真时间和 tick | 否 |
| `runtime_memory` | 可选短期/长期记忆 | 否 |
| `runtime_scenario_instance` | 场景模板实例化后的事实和状态 | 否 |

### 5.2 Agent 是否需要持久化记忆

当前业务闭环不依赖持久化记忆。原因：

- 工具调用所需事实应来自数据库的客观查询。
- 权限来自 `employee_has_role`，不是 Agent 记忆。
- 缺料、延迟、故障、质量失败都应由 Object/Link 属性推导。
- 审计和回放来自运行态日志，不依赖 LLM 自述记忆。

记忆可以作为可选增强：

- 让 Agent 表现出连续性，例如记住某供应商上周迟到。
- 做解释性复盘，例如“为什么采购员选择了这个供应商”。
- 做实验变量，例如比较有无记忆对动作选择的影响。

但记忆不能作为业务事实源。只要和数据库事实冲突，以数据库为准。

### 5.3 事件与 Action 的区别

| 维度 | 事件 | Action |
|---|---|---|
| 本质 | 描述发生了什么或触发一个情境 | 改变业务状态的受控操作 |
| 是否属于本体 | 否 | 是，定义在 `action_types` |
| 是否能直接改状态 | 否 | 是 |
| 是否需要权限校验 | 通常不需要，或由运行态校验 | 必须校验 |
| 是否可回放 | 可以作为输入重放 | 必须可审计、可重放 |

例子：

- “设备故障事件”不是本体对象。
- 事件发生后，系统或 Agent 应调用 `machine_update_status(machine, status='down', reason=...)`。
- 如果需要维修，再调用 `maintenance_create_work_order`。
- 如果影响排程，再调用 `production_reschedule_operation`。

---

## 6. 场景模板

当前 8 个场景模板用于生成模拟业务情境，不是本体对象。

| 场景 | 可验证的复杂业务 |
|---|---|
| `material_shortage_for_sales_order` | 从销售订单经 BOM 和库存推导缺料，触发采购或重排 |
| `supplier_delivery_delay` | 采购延期影响工单、排程或客户交付 |
| `machine_breakdown_affecting_operation` | 设备故障影响工序，触发维修和重排 |
| `quality_failure_on_operation` | 检验失败生成不合格项，并影响工单/产品 |
| `rush_order_inserted` | 急单插入，触发库存检查、工单、采购、排程调整 |
| `preventive_maintenance_due` | 计划保养与生产排程冲突处理 |
| `late_operation_risk` | 工序晚点风险识别和缓解 |
| `purchase_receipt_quality_rejection` | 采购收货拒收，触发质检、不合格和补采 |

场景实例化时应包含：

- 绑定对象：例如具体 `sales_order`、`product`、`machine`。
- 绑定关系路径：例如 `sales_order_has_line`、`operation_runs_on_machine`。
- 推导事实：例如 `shortage_qty`、`delay_days`、`affected_operation_count`。
- 推荐动作序列。
- 验证规则。
- 期望动作后状态。

---

## 7. 数据构造策略

### 7.1 数据来源

AdventureWorks 可以提供：

- 客户、销售订单、销售明细。
- 产品、BOM、工单、工艺路线。
- 供应商、采购订单、采购明细。
- 员工、库位、库存。

必须补充或重构：

- 角色和员工角色关系。
- 设备主数据。
- 生产排程和排程-工序关系。
- 质量检验和不合格项。
- 维修工单。
- 供应延期、设备故障、急单、拒收等场景实例。
- Action 审计和回放日志。

### 7.2 建议数据规模

| 档位 | 目标 | Object 实例 | Link 实例 | 场景实例 |
|---|---:|---:|---:|---:|
| 最小可跑 | 每个动作能跑通 | 300-600 | 700-1500 | 20-40 |
| 像样演示 | 8 类场景都有多样样本 | 2000-5000 | 5000-15000 | 100-200 |
| 复杂仿真 | 多天滚动、异常叠加、冲突处理 | 10000+ | 30000+ | 500+ |

建议优先做“像样演示”档。它足够回应评审反馈，也不会像复杂仿真那样一开始就被数据工程拖慢。

### 7.3 最小构造清单

| 对象/关系 | 建议数量 | 目的 |
|---|---:|---|
| `role` | 8 | 覆盖所有动作权限 |
| `employee` | 16-30 | 每个角色至少 2-3 人 |
| `employee_has_role` | 20-40 | 支持权限校验 |
| `product` | 80-200 | 覆盖成品、半成品、采购件、制造件 |
| `bom_component` | 150-500 | 支持缺料和组件推导 |
| `vendor` | 20-40 | 支持替代供应 |
| `vendor_supplies_product` | 100-400 | 支持采购校验 |
| `machine` | 10-30 | 支持设备故障和维修 |
| `location` | 8-20 | 支持库存和工序地点 |
| `sales_order` / `sales_order_line` | 50-300 单 / 150-1000 行 | 制造需求压力 |
| `work_order` / `operation` | 50-300 单 / 200-1500 道 | 支持排程和报工 |
| `purchase_order` / `purchase_order_line` | 30-200 单 / 80-600 行 | 支持采购延期和收货 |
| `production_schedule` | 5-30 | 支持排程版本和重排 |
| `quality_inspection` | 50-300 | 支持质量失败 |
| `nonconformance` | 20-150 | 支持不合格闭环 |
| `maintenance_work_order` | 20-150 | 支持设备故障和保养 |

### 7.4 构造数据工作量评估

当前本体下，数据构造不是“给每个 Object 填几条样例”就够。复杂业务能不能跑起来，取决于 Object、Link、Action 和场景事实是否能形成闭环。

| 数据类别 | 是否必须构造 | 原因 |
|---|---|---|
| 主数据 | 必须 | 没有产品、供应商、员工、角色、设备、库位，Action 无法校验输入 |
| 交易数据 | 必须 | 没有销售订单、采购订单、工单，Agent 没有业务压力和任务来源 |
| 关系数据 | 必须 | 缺少 Link 就无法做影响分析、权限校验、BOM 展开、库存计算 |
| 运行态数据 | 必须，但不进本体 | 审计、回放、事件、场景实例用于证明工具可审计、可回放 |
| 异常数据 | 必须 | 缺料、延期、故障、拒收、质检失败是评估 Agent 的核心 |
| 大规模历史数据 | 可选 | 用于统计、趋势、策略评估，不是第一阶段必须项 |

建议按三档推进：

| 档位 | 数据目标 | 适合验证的问题 | 风险 |
|---|---|---|---|
| 最小可跑 | 每个 Action 至少有 1 条成功路径和 1 条失败路径 | 工具 schema、权限、事务、审计能否跑通 | 业务复杂度不足，无法证明 Agent 推理价值 |
| 像样演示 | 每类场景有 10-30 个实例，跨销售、生产、采购、仓库、质量、维修 | 能否形成端到端业务闭环 | 需要认真维护引用一致性 |
| 复杂仿真 | 多天、多角色、多异常叠加，带库存消耗、排程冲突、供应扰动 | 能否作为 Agent benchmark 或策略评估环境 | 数据工程成本高，容易先陷入造数 |

因此第一阶段不建议直接做复杂仿真。更合理的是先做“像样演示”档：足够复杂，能回应评审反馈；同时规模可控，不会让数据生成本身变成主项目。

### 7.5 AdventureWorks 可复用与必须补充的数据

AdventureWorks 可以作为事实底座，但不能覆盖当前仿真所需的运行态和异常态。建议按下面方式拆分：

| 当前本体对象/关系 | AdventureWorks 可复用部分 | 必须补充部分 |
|---|---|---|
| `customer` | `Sales.Customer` | 客户优先级、仿真中的活跃需求可按规则生成 |
| `sales_order` / `sales_order_line` | `Sales.SalesOrderHeader`、`Sales.SalesOrderDetail` | 急单、插单、交期压力、未满足需求 |
| `product` | `Production.Product` | 产品分类标签：成品、采购件、制造件、关键件 |
| `bom_component` | `Production.BillOfMaterials` | 清洗有效 BOM、补充用于缺料场景的关键组件 |
| `vendor` | `Purchasing.Vendor` | 供应稳定性、延期概率、替代供应策略 |
| `vendor_supplies_product` | `Purchasing.ProductVendor` | 多供应商覆盖、标准提前期扰动 |
| `purchase_order` / `purchase_order_line` | `Purchasing.PurchaseOrderHeader`、`Purchasing.PurchaseOrderDetail` | 延迟到货、部分收货、拒收、补采 |
| `employee` | `HumanResources.Employee` | 与仿真角色绑定的可用员工 |
| `role` / `employee_has_role` | 无直接等价 | 必须构造，支撑所有动作权限 |
| `location` | `Production.Location`、`Production.ProductInventory` | 生产工位、检验区、维修区等语义标签 |
| `machine` | 无直接等价 | 必须构造，支撑设备故障、维修、排程冲突 |
| `work_order` / `operation` | `Production.WorkOrder`、`Production.WorkOrderRouting` | 工序状态、设备绑定、计划/实际时间 |
| `production_schedule` | 无直接等价 | 必须构造，表达可业务引用的排程版本 |
| `quality_inspection` | 无完整等价 | 必须构造，支撑检验动作和失败结果 |
| `nonconformance` | 无直接等价 | 必须构造，支撑质量闭环 |
| `maintenance_work_order` | 无直接等价 | 必须构造，支撑设备维修闭环 |

构造数据时要特别注意三类引用一致性：

1. 权限一致性：每个会写状态的动作都要能找到具备对应 `role` 的 `employee`。
2. 业务路径一致性：场景中的对象必须能沿 Link 走通，例如销售订单能走到产品、BOM、库存、供应商、工单和排程。
3. 状态一致性：异常场景不能只写一条描述文本，必须能通过当前对象属性和关系属性推导出来。

示例：

- 缺料场景不能只生成“Product 833 缺料”文本，而要有 `sales_order_line.order_qty`、BOM 用量、`product_stored_at_location.quantity`，并能算出 `shortage_qty > 0`。
- 设备故障不能只生成“Machine M-01 故障”事件，而要有 `operation_runs_on_machine` 和可被重排的 `production_schedule_schedules_operation`。
- 质检失败不能只生成“检验失败”消息，而要有 `quality_inspection.result = fail`，再通过 `quality_create_nonconformance` 创建 `nonconformance`。

---

## 8. MCP 工具设计

### 8.1 工具边界

MCP 工具应一一对应或包裹当前 ActionType，不再使用旧稿里的 `sales.search_customer`、`comms.send_message`、`memory.recall` 作为本体动作。

工具命名建议直接使用 Action 的 `api_name`：

- `sales_create_sales_order`
- `inventory_check_availability`
- `production_create_work_order`
- `production_create_schedule`
- `production_reschedule_operation`
- `procurement_create_purchase_order`
- `warehouse_receive_purchase_order`
- `worker_report_operation_progress`
- `machine_update_status`
- `maintenance_create_work_order`
- `maintenance_close_work_order`
- `quality_create_inspection`
- `quality_record_inspection_result`
- `quality_create_nonconformance`

运行态工具可以存在，但要和本体动作分开命名：

- `runtime_send_message`
- `runtime_list_inbox`
- `runtime_get_current_time`
- `runtime_record_event`
- `runtime_replay_action`
- `runtime_recall_memory`

### 8.2 每个动作的统一执行框架

```text
接收请求
  -> 校验参数 schema
  -> 解析调用方 employee
  -> 校验 employee_has_role
  -> 读取相关 Object/Link
  -> 校验前置条件
  -> 事务内写入 Object/Link/Link 属性
  -> 校验后置条件
  -> 写 runtime_audit_log
  -> 写 runtime_action_replay
  -> 返回结果
```

### 8.3 权限映射

| Action | 必需角色 |
|---|---|
| `sales_create_sales_order` | `sales_representative` |
| `production_create_work_order` | `production_scheduler` |
| `inventory_check_availability` | `warehouse_operator` |
| `procurement_create_purchase_order` | `buyer` |
| `warehouse_receive_purchase_order` | `warehouse_operator` |
| `worker_report_operation_progress` | `production_worker` |
| `production_create_schedule` | `production_planner` |
| `production_reschedule_operation` | `production_planner` |
| `machine_update_status` | `maintenance_technician` |
| `maintenance_create_work_order` | `maintenance_technician` |
| `maintenance_close_work_order` | `maintenance_technician` |
| `quality_create_inspection` | `quality_inspector` |
| `quality_record_inspection_result` | `quality_inspector` |
| `quality_create_nonconformance` | `quality_inspector` |

---

## 9. 复杂业务闭环

### 9.1 缺料到采购闭环

1. 场景绑定 `sales_order`、`sales_order_line`、`product`。
2. 通过 `assembly_uses_bom_component` 和 `bom_component_requires_product` 展开 BOM。
3. 通过 `product_stored_at_location.quantity` 计算可用量。
4. 发现短缺后调用 `inventory_check_availability`。
5. 如果确认短缺，采购员调用 `procurement_create_purchase_order`。
6. 到货后仓库调用 `warehouse_receive_purchase_order`。
7. 如果短缺影响已有工序，计划员调用 `production_reschedule_operation`。

### 9.2 急单插入闭环

1. 销售调用 `sales_create_sales_order` 创建急单。
2. 仓库调用 `inventory_check_availability`。
3. 生产调度调用 `production_create_work_order`。
4. 计划员调用 `production_create_schedule` 或 `production_reschedule_operation`。
5. 如果组件不足，采购调用 `procurement_create_purchase_order`。

### 9.3 设备故障闭环

1. 场景绑定 `machine` 和受影响 `operation`。
2. 维修人员调用 `machine_update_status` 将设备置为 `down`。
3. 维修人员调用 `maintenance_create_work_order`。
4. 计划员通过 `operation_runs_on_machine` 找到受影响工序。
5. 计划员调用 `production_reschedule_operation`。
6. 维修完成后调用 `maintenance_close_work_order`，必要时更新设备状态。

### 9.4 质量失败闭环

1. 质检员调用 `quality_create_inspection`。
2. 调用 `quality_record_inspection_result` 写入 `fail` 或 `rework`。
3. 调用 `quality_create_nonconformance` 创建不合格项。
4. 不合格项通过 Link 影响 `work_order` 或 `product`。
5. 生产人员可调用 `worker_report_operation_progress` 标记阻塞或返工。
6. 计划员可重排受影响工序。

### 9.5 采购拒收闭环

1. 仓库调用 `warehouse_receive_purchase_order` 写入接收数量和拒收数量。
2. 如果 `rejected_qty > 0`，质检员创建检验。
3. 检验失败后创建不合格项。
4. 采购员可创建补采订单。

---

## 10. 24 小时演示剧本

| 模拟时间 | 角色 | 业务动作 | 本体 Action |
|---|---|---|---|
| 08:00 | 销售 | 收到客户急单并创建销售订单 | `sales_create_sales_order` |
| 08:15 | 仓库 | 检查成品和组件库存 | `inventory_check_availability` |
| 08:30 | 生产调度 | 为急单创建生产工单 | `production_create_work_order` |
| 09:00 | 计划员 | 创建当天排程 | `production_create_schedule` |
| 09:30 | 场景注入 | 某关键组件短缺 | 运行态事件，不直接改本体 |
| 09:45 | 采购 | 为短缺组件创建采购订单 | `procurement_create_purchase_order` |
| 10:30 | 场景注入 | 关键设备故障 | 运行态事件，不直接改本体 |
| 10:35 | 维修 | 更新设备状态为停机 | `machine_update_status` |
| 10:45 | 维修 | 创建维修工单 | `maintenance_create_work_order` |
| 11:00 | 计划员 | 重排受影响工序 | `production_reschedule_operation` |
| 13:30 | 仓库 | 采购到货，部分拒收 | `warehouse_receive_purchase_order` |
| 14:00 | 质检 | 创建来料检验 | `quality_create_inspection` |
| 14:15 | 质检 | 记录检验失败 | `quality_record_inspection_result` |
| 14:20 | 质检 | 创建不合格项 | `quality_create_nonconformance` |
| 15:00 | 工人 | 上报工序进度 | `worker_report_operation_progress` |
| 16:30 | 维修 | 关闭维修工单并恢复设备 | `maintenance_close_work_order` |
| 17:00 | 计划员 | 根据维修完成再次重排 | `production_reschedule_operation` |

这个剧本能验证：

- 销售、生产、采购、仓库、维修、质量之间是否能通过 Object/Link 串起来。
- Action 权限是否受 `employee_has_role` 约束。
- 事件是否只作为触发，不直接修改业务事实。
- 审计和回放是否能复盘完整业务链路。

---

## 11. 实现路线图

### Phase 1：本体实例化

1. 从 AdventureWorks 抽取并映射核心对象实例。
2. 构造 `role` 和 `employee_has_role`。
3. 构造 `machine`、`production_schedule`、`quality_inspection`、`nonconformance`、`maintenance_work_order` 等补充对象。
4. 构造 29 类 Link 实例。
5. 建立最小可跑数据集。

### Phase 2：MCP Action 实现

1. 按 `Manufacturing_Action_Contracts.md` 实现 14 个动作。
2. 加入参数校验、角色校验、前置/后置条件校验。
3. 加入运行态审计和幂等。
4. 为每个动作写最小测试数据和失败用例。

### Phase 3：场景生成

1. 按 `Manufacturing_Scenario_Templates.md` 生成 8 类场景实例。
2. 每个场景绑定真实对象和关系路径。
3. 每个场景生成推荐动作序列。
4. 验证动作执行后的期望状态。

### Phase 4：Agent 仿真

1. 将 Agent 绑定到 `employee` 和 `role`。
2. 每个 Agent 只获得与角色匹配的 Action 工具。
3. 用运行态消息和事件触发 Agent 决策。
4. 可选加入记忆，但所有事实判断仍以数据库查询为准。

### Phase 5：评估与回放

1. 从 `runtime_audit_log` 回放动作链。
2. 统计每个场景是否完成闭环。
3. 评估越权调用、错误参数、重复调用是否被拒绝。
4. 评估复杂场景下 Agent 是否选择合理动作。

---

## 12. 对反馈的回应

### 反馈 1：MCP 工具需要把原始表封装成安全、可审计、可回放、可约束的业务动作

当前设计已经回应：

- 原始表不直接暴露。
- 14 个 Action 是唯一业务写入口。
- `employee_has_role` 提供权限约束。
- Action 契约定义前置条件、写入对象、后置条件、失败模式、审计字段。
- 运行态审计和回放表记录每次动作。

### 反馈 2：三层记忆看不到必要性

当前设计已经调整：

- 持久化记忆不是核心必需能力。
- Agent 操作依赖数据库客观事实，而不是记忆。
- 记忆只作为可选运行态增强，不进入本体，不作为业务事实。

### 反馈 3：模拟事件数据集需要业务事实配套，最好给例子

当前设计已经回应：

- 8 个场景模板明确了绑定对象、绑定路径、推导事实、校验规则、推荐动作和期望状态。
- 事件不再作为本体对象，而是作为场景实例或运行态触发。
- 每个事件都必须绑定现有 Object/Link，并通过 Action 改变状态。

---

## 13. 下一步

最合理的下一步不是继续扩本体，而是构造中等规模数据集：

- 约 2000-5000 个 Object 实例。
- 约 5000-15000 个 Link 实例。
- 约 100-200 个场景实例。
- 覆盖 14 个 Action 的成功路径和失败路径。

完成后再评估是否需要新增对象，例如班次、设备能力、物料预留、供应承诺、客户承诺交期等。不要在没有数据和动作验证前继续膨胀本体。
