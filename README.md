# 基于SpringBoot+Vue的企业费用报销与预算控制系统

**项目编号** `NEW-061`  
**技术栈** Spring Boot / Vue / MySQL

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 NEW-061，基于SpringBoot+Vue的企业费用报销与预算控制系统」。具体材料以回复为准。

## 项目简介

这套系统把员工费用报销和部门预算放进同一条流程。员工提交时选择费用科目，负责人按职责审批，财务复核票据并记录打款。预算随单据状态变化，相关人员可以看到实际支出、申请占用和剩余金额，及早发现某个部门或科目的支出压力。

#### 谁在使用

- **员工**　填写事由、费用明细与金额，上传发票或相关凭证，提交后查看审批进度和打款结果。
- **部门经理**　审核本部门的申请，查看预算使用情况，按规则处理超预算或需要补充材料的申请。
- **财务人员**　维护预算科目和部门额度，复核票据，登记付款，并按部门、科目和月份汇总费用。

#### 一笔报销怎么走

财务先整理预算科目，设置各部门的年度或季度额度。员工在报销单里填写明细、选择科目并上传发票，系统按申请金额核对对应科目的余额。正常申请进入部门经理审批，超过额度的申请进入相应的特批流程。财务收到通过审批的单据后继续核对票据与明细，再处理付款事项。打款完成的记录可以回查凭证号，并计入月度费用报表。

预算会随报销单流转。员工提交申请后，系统先占用相应额度。申请驳回时释放占用，通过后按业务流程计入实际支出。查看预算时可以按部门与科目追踪已使用、待报销和可用金额。预算看板及时反映正在审批的申请对余额的影响，管理人员可以结合当前进度评估后续支出。

#### 审核、报表与查询

审核页面负责集中展示申请人、事由、费用科目、金额明细和附件，让审核者能在一处核对申请内容和凭证。财务核对票据之后，可以继续查看付款进度与处理结果。报表从部门和科目两个维度汇总费用，便于查阅月度支出、预算使用情况及仍在处理中的报销。对汇总数字有疑问时，可回查对应的报销单和付款记录。

#### 技术设计与演示

案例使用 Spring Boot、Vue 3、Element Plus 和 MySQL。前端为员工、部门经理和财务提供相应的操作界面，后端负责报销状态流转与预算校验，数据库关联报销单、费用科目、预算额度、审批和打款记录。界面图展示工作台、财务复核、打款、预算、票据和报表等环节。

可以先建立一个有可用额度的费用科目，再提交一笔普通报销，分别核对预算占用、审批流转和付款结果。换用超出余额的申请后，可以查看特批路径。最后再观察驳回的申请是否释放额度，并对照月度报表中的金额核对记录。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-061/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-061/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-061/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-061/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-061/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-061/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-061/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-061/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-061/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-061/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-061/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-061/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-061/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-061/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-061/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-061/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-061/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-061/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-061/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-061/10.jpg)

### 功能要点

- 报销申请

- 审批

- 预算与报表

### 演示视频

原项目包含演示视频。联系时发送「领取项目 NEW-061」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
