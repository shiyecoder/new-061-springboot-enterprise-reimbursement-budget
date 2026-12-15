# 基于SpringBoot+Vue的企业费用报销与预算控制系统

**项目编号** `NEW-061`  
**技术栈** Spring Boot / Vue / MySQL

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 NEW-061，基于SpringBoot+Vue的企业费用报销与预算控制系统」。具体材料以回复为准。

## 项目简介

报销单在线提交与多级审批，费用科目自动归集，申请时占用预算、报销时冲销，预算使用率实时可见，超标自动拦截并走特批。

报销靠纸质单据贴票、领导签字，一张单子跑三个部门。预算到了年底才发现超支，费用科目也归集不准，财务只能事后调账。

#### 适用角色

- **员工**　提交报销、查看审批进度与打款。
- **部门经理**　审批本部门报销、查看部门预算。
- **财务**　复核票据、打款、预算维护与报表。

#### 核心功能

**报销申请**

- **填单**　科目、金额、事由、上传发票。
- **预算校验**　实时候选科目余额。
- **草稿与撤回**　未审批可撤回修改。

**审批**

- **超预算特批**　超 10% 需总经理。
- **转交与加签**　审批人不在可转交。

**预算与报表**

- **使用率**　实时展示已用/占用/剩余。
- **月度报表**　按部门与科目汇总。

#### 业务流程与规则

**核心业务流程**

财务维护预算科目与各部门年度/季度额度。员工填写报销单、上传发票、选择科目。系统校验科目余额，超预算转特批流程。部门经理审批，财务复核票据合规性。审批通过后占用额度转为实际支出。打款完成，生成凭证号，月度出部门费用报表。

**关键业务规则**

超预算 10% 以内部门经理可批，超过需总经理特批。报销单提交后立即冻结对应预算额度，驳回后释放。

#### 系统设计

- **分层约定**　Controller 只做参数校验与协议转换，业务规则全部落在 Service，Mapper 只负责数据访问。跨表事务在 Service 层用 @Transactional 声明，禁止在 Controller 中开启事务。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/48d7a74213bd28c9f7a3e846bb9b09aaceddf867/assets/project-details/new-061/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/48d7a74213bd28c9f7a3e846bb9b09aaceddf867/assets/project-details/new-061/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/48d7a74213bd28c9f7a3e846bb9b09aaceddf867/assets/project-details/new-061/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/48d7a74213bd28c9f7a3e846bb9b09aaceddf867/assets/project-details/new-061/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/48d7a74213bd28c9f7a3e846bb9b09aaceddf867/assets/project-details/new-061/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/48d7a74213bd28c9f7a3e846bb9b09aaceddf867/assets/project-details/new-061/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/48d7a74213bd28c9f7a3e846bb9b09aaceddf867/assets/project-details/new-061/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/48d7a74213bd28c9f7a3e846bb9b09aaceddf867/assets/project-details/new-061/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/48d7a74213bd28c9f7a3e846bb9b09aaceddf867/assets/project-details/new-061/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/48d7a74213bd28c9f7a3e846bb9b09aaceddf867/assets/project-details/new-061/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/48d7a74213bd28c9f7a3e846bb9b09aaceddf867/assets/project-details/new-061/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/48d7a74213bd28c9f7a3e846bb9b09aaceddf867/assets/project-details/new-061/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/48d7a74213bd28c9f7a3e846bb9b09aaceddf867/assets/project-details/new-061/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/48d7a74213bd28c9f7a3e846bb9b09aaceddf867/assets/project-details/new-061/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/48d7a74213bd28c9f7a3e846bb9b09aaceddf867/assets/project-details/new-061/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/48d7a74213bd28c9f7a3e846bb9b09aaceddf867/assets/project-details/new-061/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/48d7a74213bd28c9f7a3e846bb9b09aaceddf867/assets/project-details/new-061/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/48d7a74213bd28c9f7a3e846bb9b09aaceddf867/assets/project-details/new-061/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/48d7a74213bd28c9f7a3e846bb9b09aaceddf867/assets/project-details/new-061/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/48d7a74213bd28c9f7a3e846bb9b09aaceddf867/assets/project-details/new-061/10.jpg)

### 功能要点

- 报销申请

- 审批

- 预算与报表

### 演示视频

原项目包含演示视频。联系时发送「领取项目 NEW-061」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
