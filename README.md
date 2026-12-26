# logistics-miniprogram

物流智能客服系统 · 微信小程序客户端。面向客户，提供运单查询、智能问答、异常上报与处理进度跟踪。

> 所属毕业设计：面向第三方物流的智能客服系统（山东大学）

## 技术栈

- 原生微信小程序（WXML / WXSS / JS）
- 微信开发者工具
- 请求封装在统一模块，便于切换模拟与真实地址

## 主要功能

| 模块 | 内容 |
| --- | --- |
| 运单查询 | 按运单号查询轨迹与状态 |
| 智能问答 | 时效、服务条款、理赔规则问答 |
| 异常上报 | 图片与文字描述上报破损 / 丢失 / 拒收 |
| 进度跟踪 | 查看工单处理进度与客服回复 |

## 开发顺序与验收

1. 先做查件与问答
2. 再做图片和描述上报
3. 最后做进度跟踪
4. 把所有请求封装在一个模块，便于切换模拟与真实地址
5. 微信开发者工具导入含 `project.config.json` 的目录，使用测试数据
6. 真机的 `127.0.0.1` 指向手机自身，真机联调改用获准的测试域名
7. 同一工单号可从小程序上报、客服确认，到客户查看结案

## 接口契约约定

- 与后端对接基础字段：`requestId`、`waybillId`、`ticketId`、`status`、`updatedAt`、`errorCode`
- 时间字段统一带时区
- 客户只能查看自己的运单，权限由后端校验

## 仓库地址

- GitHub：`git@github.com:Vivian20041020/logistics-miniprogram.git`

## 相关仓库

- [logistics-backend](../logistics-backend) — Spring Cloud 后端服务（8080）
- [logistics-web](../logistics-web) — Vue 3 客服工作台 / 运营管理看板（5173）
- [logistics-ai](../logistics-ai) — AI 推理 / RAG / 多智能体服务（8100）
- [logistics-ocr](../logistics-ocr) — 面单 OCR 识别服务（8200）

## 提交规范

提交前必须排除：`.env`、密钥、内部地址、日志、面单照片、真实合同、模型权重及虚拟环境。
