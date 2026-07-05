# 制造业场景模板

> 范围：本文定义用于生成模拟业务情境的数据模板。
> 这些模板不是 Ontology 对象。模板只绑定已有 Manufacturing Ontology 对象和关系，推导业务事实，并推荐可调用的动作。

## 模板规则

- 场景必须绑定已有 Object 实例。
- 场景必须从 Object/Link 属性中推导可度量事实。
- 场景不能直接修改状态。
- 状态变化只能通过动作发生。
- 生成的场景记录属于运行态/测试数据，不属于 Manufacturing Ontology。

## 1. `material_shortage_for_sales_order`

业务含义：由于产品或 BOM 组件可用量不足，客户需求无法按量满足。

必需事实：
- `sales_order`
- `sales_order_line`
- `product`
- 订购产品由组件制造时需要 `bom_component`
- `location`
- `product_stored_at_location.quantity`

绑定路径：
- `customer_places_sales_order`
- `sales_order_has_line`
- `sales_order_line_requests_product`
- `assembly_uses_bom_component`
- `bom_component_requires_product`
- `product_stored_at_location`

推导事实：
- `required_qty = sales_order_line.order_qty`
- `component_required_qty = order_qty * bom_component.per_assembly_qty`
- `available_qty = sum(product_stored_at_location.quantity)`
- `shortage_qty = required_qty - available_qty`，或 `component_required_qty - component_available_qty`

校验规则：
- `shortage_qty > 0`
- 每个引用产品都存在。
- 如果使用组件短缺，BOM 组件必须属于被订购产品。

推荐动作：
- `inventory_check_availability`
- `procurement_create_purchase_order`
- 短缺影响活动生产时调用 `production_reschedule_operation`

期望动作后状态：存在覆盖短缺产品/组件的采购订单，或生产排程已调整以吸收短缺影响。

## 2. `supplier_delivery_delay`

业务含义：采购订单明细预计晚于交期到达，可能影响生产或客户交付。

必需事实：
- `vendor`
- `purchase_order`
- `purchase_order_line`
- `product`
- 可选受影响 `work_order`
- 可选受影响 `sales_order`

绑定路径：
- `purchase_order_from_vendor`
- `purchase_order_has_line`
- `purchase_order_line_requests_product`
- `vendor_supplies_product`
- 可选 `sales_order_drives_work_order`
- 可选 `work_order_builds_product`

生成字段：
- `delay_days`
- `delay_reason`
- `new_expected_receipt_date`
- `confidence`

校验规则：
- 采购订单明细尚未完全接收。
- `delay_days > 0`
- 新预计到货日期晚于当前交期。
- 供应商必须是采购订单上的供应商。

推荐动作：
- 切换或追加替代供应时调用 `procurement_create_purchase_order`
- 受影响工序需要延期时调用 `production_reschedule_operation`
- 延迟到货实际抵达后才调用 `warehouse_receive_purchase_order`

期望动作后状态：生产排程反映延迟，或已有替代采购覆盖。

## 3. `machine_breakdown_affecting_operation`

业务含义：设备变为不可用，并影响已排程或正在执行的工序。

必需事实：
- `machine`
- `operation`
- 可选 `production_schedule`
- 可选 `work_order`
- `employee`

绑定路径：
- `operation_runs_on_machine`
- `work_order_has_operation`
- 可选 `production_schedule_schedules_operation`
- 可选 `employee_reports_operation`

生成字段：
- `new_machine_status = down`
- `reason`
- `estimated_repair_hours`
- `affected_operation_count`

校验规则：
- 设备存在。
- 至少一道工序在该设备上运行。
- 设备当前状态尚未是 `down`。

推荐动作：
- `machine_update_status`
- `maintenance_create_work_order`
- `production_reschedule_operation`

期望动作后状态：设备状态被更新；需要维修时存在维修工单；已排程工序被移动，或由下游实现标记为阻塞。

## 4. `quality_failure_on_operation`

业务含义：产品或工序检验失败，需要进入不合格处理。

必需事实：
- `operation`
- `product`
- `employee`
- 可选 `work_order`

绑定路径：
- `work_order_has_operation`
- `work_order_builds_product`
- `quality_inspection_for_operation`
- `quality_inspection_for_product`

生成字段：
- `inspection_type`
- `result = fail`
- `defect_type`
- `severity`
- `reason`

校验规则：
- 工序存在。
- 产品存在。
- 检验目标必须是工序或产品。
- 创建不合格项前，结果必须是 `fail` 或 `rework`。

推荐动作：
- `quality_create_inspection`
- `quality_record_inspection_result`
- `quality_create_nonconformance`
- 可选调用 `worker_report_operation_progress` 将工序标记为阻塞或返工。

期望动作后状态：失败检验已记录；不合格项存在，并关联到检验和受影响工单/产品。

## 5. `rush_order_inserted`

业务含义：紧急客户需求进入，需要插入生产和/或采购流程。

必需事实：
- `customer`
- `employee`
- `product`
- `location`
- 可选已有 `production_schedule`

绑定路径：
- `product_stored_at_location`
- `vendor_supplies_product`
- 可选 `production_schedule_schedules_operation`

生成字段：
- `rush_quantity`
- `requested_due_date`
- `priority = critical`
- `reason`

校验规则：
- 客户存在。
- 产品存在且可销售。
- 加急数量大于 0。
- 期望交期早于正常提前期或当前排程承诺。

推荐动作：
- `sales_create_sales_order`
- `inventory_check_availability`
- `production_create_work_order`
- `production_reschedule_operation`
- 组件/物料短缺时调用 `procurement_create_purchase_order`

期望动作后状态：销售订单存在；工单存在或库存覆盖已确认；需要生产时排程已更新。

## 6. `preventive_maintenance_due`

业务含义：设备需要计划性保养，以免影响生产。

必需事实：
- `machine`
- `employee`
- 可选已排程 `operation`
- 可选 `production_schedule`

绑定路径：
- `operation_runs_on_machine`
- 可选 `production_schedule_schedules_operation`

生成字段：
- `maintenance_due_date`
- `priority`
- `reason`
- `estimated_duration_hours`

校验规则：
- 设备存在。
- 除非允许重复维修，设备当前不能已有打开的维修工单。
- 保养到期日在计划周期内。

推荐动作：
- `maintenance_create_work_order`
- 保养时间与已排程工序冲突时调用 `production_reschedule_operation`

期望动作后状态：维修工单存在；冲突工序被重排，或按策略明确保持不变。

## 7. `late_operation_risk`

业务含义：某道工序存在错过排程结束时间或工单交期的风险。

必需事实：
- `operation`
- `work_order`
- 可选 `production_schedule`
- 可选 `machine`
- 可选 `employee`

绑定路径：
- `work_order_has_operation`
- `production_schedule_schedules_operation`
- `operation_runs_on_machine`
- `operation_occurs_at_location`

推导事实：
- `scheduled_end`
- `work_order_due_date`
- `lateness_hours = scheduled_end - work_order_due_date`

校验规则：
- 工序存在。
- 计划结束时间存在。
- `lateness_hours > 0`，或工序在计划结束后仍未完成。

推荐动作：
- `production_reschedule_operation`
- `worker_report_operation_progress`
- 延误原因与设备相关时调用 `machine_update_status`

期望动作后状态：排程或工序状态反映缓解措施。

## 8. `purchase_receipt_quality_rejection`

业务含义：采购到货中存在拒收数量，可能需要补货或质量跟进。

必需事实：
- `purchase_order`
- `purchase_order_line`
- `product`
- `vendor`
- `location`
- `employee`

绑定路径：
- `purchase_order_from_vendor`
- `purchase_order_has_line`
- `purchase_order_line_requests_product`
- `product_stored_at_location`

生成字段：
- `received_qty`
- `rejected_qty`
- `defect_type`
- `severity`
- `reason`

校验规则：
- 采购订单明细存在，且仍可收货。
- `rejected_qty > 0`
- 除非允许超收，否则 `received_qty + rejected_qty <= open_qty`。

推荐动作：
- `warehouse_receive_purchase_order`
- `quality_create_inspection`
- `quality_record_inspection_result`
- `quality_create_nonconformance`
- 可选调用 `procurement_create_purchase_order` 采购替换物料。

期望动作后状态：合格数量更新产品-库位库存；拒收数量记录在采购明细上；如需要跟进，则质量问题存在。
