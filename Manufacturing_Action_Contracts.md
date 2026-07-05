# 制造业动作契约

> 范围：本文定义 `Manufacturing_Ontology_Registry.json` 中 Manufacturing Ontology 可暴露给 MCP/Agent 的业务动作契约。
> 事件、审计日志、Agent 记忆、回放记录属于运行态，不是 Manufacturing Ontology 的对象。

## 契约规则

每个动作都必须实现为受约束的业务操作，不能退化成原始表 CRUD。

所有会修改状态且接收 `employee` 的动作，都必须通过 `employee_has_role` 校验员工是否具备该动作要求的 `role`。`role` 是业务职责/权限对象，不是 Agent 运行态对象。

- 输入只能引用 ActionType 声明的对象实例或基础值。
- 读取必须基于本体中的 Object/Link 定义。
- 写入只能创建或更新声明过的 Object、Link 或 Link 属性。
- 修改前必须校验前置条件。
- 修改后必须校验后置条件。
- 每次修改都必须在 Manufacturing Ontology 之外写运行态审计记录。

## 1. `sales_create_sales_order`

目的：创建客户需求。

输入：
- `customer`
- `employee`
- `items_json`：`{ product_id, quantity, unit_price }[]`
- `due_date`
- 必需角色：`sales_representative`

读取：
- `customer`
- `employee`
- `product`

前置条件：
- 客户存在且处于有效状态。
- 员工存在，并通过 `employee_has_role` 具备 `sales_representative` 角色。
- 每个产品都存在且可销售。
- 每个数量都大于 0。
- 交期不能早于订单日期。

写入：
- `sales_order`
- `sales_order_line`

创建关系：
- `customer_places_sales_order`
- `employee_creates_sales_order`
- `sales_order_has_line`
- `sales_order_line_requests_product`

后置条件：
- 销售订单至少有一条明细。
- 每条明细都且仅引用一个产品。
- 订单总额与明细数量、单价一致。

失败模式：
- 客户、员工或产品不存在。
- 数量不是正数。
- 交期非法。
- 幂等键重复。

审计字段：调用方、员工、客户、销售订单、产品列表、修改前后总额、业务原因。

## 2. `inventory_check_availability`

目的：计算可用量和短缺量。

输入：
- `product`
- `required_quantity`
- 由员工驱动的业务流程调用时，必需角色为 `warehouse_operator`

读取：
- `product_stored_at_location.quantity`
- `assembly_uses_bom_component`
- `bom_component_requires_product`

前置条件：
- 产品存在。
- 需求数量大于 0。

写入：无。

返回：
- 按库位汇总的可用量。
- 装配件对应的组件需求。
- 短缺数量。

后置条件：不修改本体状态。

失败模式：
- 产品不存在。
- 需求数量非法。

审计字段：调用方、产品、需求数量、计算出的可用量、计算出的短缺量。

## 3. `production_create_work_order`

目的：创建可执行的生产工单。

输入：
- 可选 `sales_order`
- `product`
- `quantity`
- `due_date`
- 必需角色：`production_scheduler`

读取：
- `product`
- `assembly_uses_bom_component`
- `bom_component_requires_product`
- `product_stored_at_location`

前置条件：
- 产品存在且可制造。
- 数量大于 0。
- 交期有效。
- 如果传入来源销售订单，该订单必须存在且仍有未满足需求。

写入：
- `work_order`
- 计划态 `operation`

创建关系：
- 有来源销售订单时创建 `sales_order_drives_work_order`
- `work_order_builds_product`
- `work_order_has_operation`
- 已知工艺地点时创建 `operation_occurs_at_location`
- 已知设备分配时创建 `operation_runs_on_machine`

后置条件：
- 工单只对应一个待生产产品。
- 工单至少包含一道工序。
- 同一工单内工序顺序有序且不重复。

失败模式：
- 产品不可制造。
- 缺少工艺路线数据。
- 数量或交期非法。
- 需求已完全满足。

审计字段：调用方、产品、数量、来源销售订单、新建工单、新建工序。

## 4. `production_create_schedule`

目的：创建生产排程/APS 计划。

输入：
- `employee`
- `name`
- `operations_json`：`{ operation_id, scheduled_start, scheduled_end, machine_id? }[]`
- 必需角色：`production_planner`

读取：
- `employee`
- `operation`
- `operation_runs_on_machine`
- `operation_occurs_at_location`
- `machine`

前置条件：
- 员工存在，并通过 `employee_has_role` 具备 `production_planner` 角色。
- 所有工序都存在。
- 计划结束时间不能早于计划开始时间。
- 除非策略明确允许，否则不能产生硬性设备冲突。

写入：
- `production_schedule`

创建关系：
- `production_schedule_schedules_operation`，并写入 `scheduled_start`、`scheduled_end`

后置条件：
- 排程至少包含一道工序。
- 每道已排程工序都有有效的开始/结束时间。

失败模式：
- 工序不存在。
- 时间窗口非法。
- 设备冲突。
- 同一计划周期内排程名称重复。

审计字段：调用方、员工、排程、工序数量、冲突检查结果。

## 5. `production_reschedule_operation`

目的：更新某道工序在排程中的时间位置。

输入：
- `production_schedule`
- `operation`
- `scheduled_start`
- `scheduled_end`
- `reason`
- 必需角色：`production_planner`

读取：
- `production_schedule_schedules_operation`
- `operation_runs_on_machine`
- `machine`

前置条件：
- 排程存在且可编辑；员工上下文必须通过 `employee_has_role` 具备 `production_planner` 角色。
- 工序已在排程中，或可按策略插入。
- 计划结束时间不能早于计划开始时间。
- 设备/资源冲突已被解决，或被策略显式接受。

写入：
- `production_schedule_schedules_operation.scheduled_start`
- `production_schedule_schedules_operation.scheduled_end`

后置条件：
- 该工序在该排程中只有一个有效排程位置。
- 排程时间保持有效。

失败模式：
- 排程已关闭。
- 时间窗口非法。
- 设备冲突。
- 工序不存在。

审计字段：调用方、排程、工序、旧时间窗口、新时间窗口、原因。

## 6. `procurement_create_purchase_order`

目的：通过供应商补充物料。

输入：
- `vendor`
- `employee`
- `items_json`：`{ product_id, quantity, unit_price, due_date }[]`
- `reason`
- 必需角色：`buyer`

读取：
- `vendor`
- `employee`
- `product`
- `vendor_supplies_product`
- 可选需求上下文：`sales_order_line_requests_product` 或 `bom_component_requires_product`

前置条件：
- 供应商存在且有效。
- 员工存在，并通过 `employee_has_role` 具备 `buyer` 角色。
- 每个产品都存在。
- 每个产品都存在对应的 `vendor_supplies_product`。
- 数量大于 0。
- 单价非负。

写入：
- `purchase_order`
- `purchase_order_line`

创建关系：
- `purchase_order_from_vendor`
- `employee_creates_purchase_order`
- `purchase_order_has_line`
- `purchase_order_line_requests_product`

后置条件：
- 采购订单至少有一条明细。
- 每条明细引用的产品都可由该供应商供应。
- PO 状态按实现策略进入打开/已提交状态。

失败模式：
- 供应商不能供应该产品。
- 数量或价格非法。
- 员工缺少 `buyer` 角色。
- 幂等键重复。

审计字段：调用方、供应商、员工、产品、数量、价格、原因。

## 7. `warehouse_receive_purchase_order`

目的：将采购到货接收入库。

输入：
- `purchase_order`
- `location`
- `received_items_json`：`{ purchase_order_detail_id, received_qty, rejected_qty, note? }[]`
- 必需角色：`warehouse_operator`

读取：
- `purchase_order`
- `purchase_order_has_line`
- `purchase_order_line_requests_product`
- `location`
- `product_stored_at_location`

前置条件：
- 采购订单存在，且处于打开或部分收货状态。
- 库位存在。
- 接收数量和拒收数量均非负。
- 除非允许超收，否则接收数量加拒收数量不能超过未结数量。

写入：
- `purchase_order_line.received_qty`
- `purchase_order_line.rejected_qty`
- `product_stored_at_location.quantity`

后置条件：
- 合格接收数量增加产品-库位库存数量。
- PO 明细收货状态一致。
- 只有当所有明细都完成接收或拒收时，采购订单才可关闭。

失败模式：
- PO 已关闭。
- 明细未知。
- 数量非法。
- 库位不允许存放该产品。

审计字段：调用方、采购订单、库位、收货明细、合格/拒收数量。

## 8. `worker_report_operation_progress`

目的：上报生产执行进度。

输入：
- `operation`
- `employee`
- `status`
- `quantity_completed`
- `reason`
- 必需角色：`production_worker`

读取：
- `operation`
- `work_order_has_operation`
- `operation_runs_on_machine`
- `operation_occurs_at_location`
- `employee`

前置条件：
- 工序存在。
- 员工存在，并通过 `employee_has_role` 具备 `production_worker` 角色。
- 状态流转有效。
- 完成数量非负，且除非明确允许，否则不能超过工单数量。

写入：
- `operation.actual_start_date`
- `operation.actual_end_date`
- `operation.status`

创建或更新关系：
- `employee_reports_operation`

后置条件：
- 工序状态与时间戳一致。
- 已完成工序必须有实际结束时间。

失败模式：
- 状态流转非法。
- 工序不存在。
- 完成数量超报。
- 员工缺少 `production_worker` 角色。

审计字段：调用方、员工、工序、旧状态、新状态、完成数量、原因。

## 9. `machine_update_status`

目的：变更设备运行状态。

输入：
- `machine`
- `employee`
- `status`
- `reason`
- 必需角色：`maintenance_technician`

读取：
- `machine`
- `operation_runs_on_machine`
- `employee`

前置条件：
- 设备存在。
- 员工存在，并通过 `employee_has_role` 具备 `maintenance_technician` 角色。
- 状态流转有效。

写入：
- `machine.status`

后置条件：
- 设备状态反映上报结果。
- 如果状态会阻塞活动工序，受影响工序可通过 `operation_runs_on_machine` 查询到。

失败模式：
- 状态非法。
- 设备不存在。
- 员工缺少 `maintenance_technician` 角色。

审计字段：调用方、员工、设备、旧状态、新状态、原因。

## 10. `maintenance_create_work_order`

目的：针对设备故障或计划保养需求创建维修工单。

输入：
- `machine`
- 可选 `employee`
- `priority`
- `reason`
- 必需角色：`maintenance_technician`

读取：
- `machine`
- `employee`

前置条件：
- 设备存在。
- 优先级有效。
- 如果分配员工，该员工必须存在并通过 `employee_has_role` 具备 `maintenance_technician` 角色。

写入：
- `maintenance_work_order`

创建关系：
- `machine_has_maintenance_work_order`
- 分配员工时创建 `employee_assigned_maintenance_work_order`

后置条件：
- 维修工单处于打开状态。
- 维修工单只引用一台设备。

失败模式：
- 设备不存在。
- 优先级非法。
- 被分配员工缺少 `maintenance_technician` 角色。

审计字段：调用方、设备、分配员工、优先级、原因、新建维修工单。

## 11. `maintenance_close_work_order`

目的：关闭维修工单，并可选择同步恢复设备状态。

输入：
- `maintenance_work_order`
- `employee`
- `resolution`
- 可选 `machine_status`
- 必需角色：`maintenance_technician`

读取：
- `maintenance_work_order`
- `machine_has_maintenance_work_order`
- `employee`

前置条件：
- 维修工单存在且打开。
- 员工存在，并通过 `employee_has_role` 具备 `maintenance_technician` 角色。
- 必须提供处理结论。

写入：
- `maintenance_work_order.status`
- `maintenance_work_order.closed_at`
- 可选 `machine.status`

后置条件：
- 维修工单已关闭。
- 如果提供设备状态，设备状态必须与处理结论一致。

失败模式：
- 工单已关闭。
- 缺少处理结论。
- 设备状态非法。

审计字段：调用方、员工、维修工单、设备、处理结论、旧/新状态。

## 12. `quality_create_inspection`

目的：创建质量检验活动。

输入：
- `employee`
- 可选 `operation`
- 可选 `product`
- `inspection_type`
- 必需角色：`quality_inspector`

读取：
- `employee`
- `operation`
- `product`

前置条件：
- 员工存在，并通过 `employee_has_role` 具备 `quality_inspector` 角色。
- 至少提供一个检验目标。
- 检验类型有效。

写入：
- `quality_inspection`

创建关系：
- `employee_performs_quality_inspection`
- 提供工序时创建 `quality_inspection_for_operation`
- 提供产品时创建 `quality_inspection_for_product`

后置条件：
- 检验处于打开或待处理状态。
- 检验有目标和检验员。

失败模式：
- 员工缺少 `quality_inspector` 角色。
- 缺少检验目标。
- 检验类型非法。

审计字段：调用方、检验员、目标工序/产品、检验类型。

## 13. `quality_record_inspection_result`

目的：记录质量检验结果。

输入：
- `quality_inspection`
- `result`
- `reason`
- 必需角色：`quality_inspector`

读取：
- `quality_inspection`
- 指向工序/产品的目标关系。

前置条件：
- 检验存在且打开。
- 检验结果有效。

写入：
- `quality_inspection.result`
- `quality_inspection.status`
- `quality_inspection.inspected_at`
- `quality_inspection.reason`

后置条件：
- 检验结果已记录。
- 失败结果可作为 `quality_create_nonconformance` 的前置条件。

失败模式：
- 检验已关闭。
- 结果非法。

审计字段：调用方、检验、旧结果、新结果、原因。

## 14. `quality_create_nonconformance`

目的：创建需要处置的质量不合格项。

输入：
- `quality_inspection`
- 可选 `work_order`
- 可选 `product`
- `severity`
- `defect_type`
- `reason`
- 必需角色：`quality_inspector`

读取：
- `quality_inspection`
- `work_order`
- `product`

前置条件：
- 质量检验存在。
- 严重度和缺陷类型已提供。
- 至少提供一个受影响对象，或可从检验目标推断得到。

写入：
- `nonconformance`

创建关系：
- `quality_inspection_finds_nonconformance`
- 提供工单时创建 `nonconformance_affects_work_order`
- 提供产品时创建 `nonconformance_affects_product`

后置条件：
- 不合格项处于打开状态。
- 不合格项引用发现它的检验。

失败模式：
- 检验不存在。
- 缺少受影响对象。
- 严重度非法。

审计字段：调用方、检验、受影响工单/产品、严重度、缺陷类型、原因。
