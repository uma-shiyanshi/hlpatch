# 继承 MDB 直读端点（E 阶段，2026-11-29）

## 定位

补齐种马/继承数据链的"MDB 直读层"：五个只读端点把 `master.mdb` 里的种马底表直接导出为 JSON，与既有 `/inherit/pair_compat`（计算型）互补——底表在手，任意角色对的相性可离线复算。

SQL 与 Uma_headless `tools/headless/export_master_names.py` 逐列对齐（该脚本已用 PC 端 master.mdb 验证过同款查询）。

## 端点

| 端点 | 表 | 说明 |
|---|---|---|
| `/inherit/factor_table` | succession_factor LEFT JOIN text_data(147) | 全量因子导出：factor_id / factor_group_id / rarity / grade / factor_type / effect_group_id / name / rarity_star / factor_type_label |
| `/inherit/relation_table` | succession_relation + succession_relation_member | 相性两张底表：relation(relation_type, relation_point) + member(relation_type, chara_id) |
| `/inherit/win_saddle_table` | single_mode_wins_saddle | 胜鞍表：id / relation_group_id / win_saddle_type；S(XY)=双方胜鞍 relation_group 交集×3 分，type=0 三冠套装不计入 |
| `/inherit/story_succession_flags` | single_mode_story_data (filtered) | `show_succession != 0` 的行（继承事件触发位） |
| `/inherit/text_names?category=N` | text_data | 按类别导出文本，默认 147=因子名；4=卡名、47=技能名、23=交换道具名 |

## 语义边界（证据锚）

- rarity 1/2/3 = ★/★★/★★★；`FactorData.get_FactorLv()` 实测常为 0，**不能当星级**，星级必须由 factor_id 关联 succession_factor.rarity 读取（umamusume-scenario-mechanics evidence 2026-08-07）。
- factor_type：1=蓝(五维) / 2=红·粉(适性) / 3=固有(本体技能继承)。
- 完整相性 = 基础相性（relation_point 共有群组之和）+ 胜鞍交集×3；`/inherit/pair_compat` 只覆盖前者并带逐项明细。
- 全部端点 `source=current_mdb`：结果来自设备当前 MDB，非写死表。

## 实现与构建

- 分支：`workbench/inherit-mdb-table-endpoints-20261129`（源码最终形态直提交，CI 不打补丁）
- 工作流：`.github/workflows/build-inherit-mdb-tables.yml`（endpoint_stage=E-inherit-mdb-tables）
- 本地自查：host `cargo check` 通过（新增行无 error/warning；新增行脱敏审计词零命中）
- `runtime_validation=pending_device_execution`：SO 编译绿后待设备实测各端点返回样本
