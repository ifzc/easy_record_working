# 易记工 Web

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)

面向施工团队的记工前端。按项目选择员工和日期，分别登记常规班次与加班工时，再按月查看出勤情况或导出 Excel 明细。

采用 Next.js 16、React 19、TypeScript 和 Tailwind CSS。仓库仅包含 Web 前端，登录、数据存储和 Excel 导入导出需要配套的 `easy_record_working_api` 服务。

## 本地开发

准备 Node.js 22 和 npm，在仓库根目录新建 `.env.local`，将地址指向自己的开发后端。下例假设后端监听 5000 端口。

```dotenv
NEXT_PUBLIC_API_BASE=http://localhost:5000
```

**先配置地址，再启动前端。** [示例文件](./.env.example) 和 [客户端默认值](./app/lib/api.ts) 都指向线上服务。变量缺失或为空时会回退到该地址。请求路径已包含 `/api`，请勿重复添加。`NEXT_PUBLIC_` 变量会暴露给浏览器，请勿放入密钥。

```sh
npm ci
npm run dev
```

打开 [本地前端](http://localhost:3000)，用开发账号登录。在浏览器网络面板确认 `/api/employees` 和 `/api/projects` 请求发往开发后端。修改地址后请重启开发服务，生产部署则需重新构建。

## 试记一笔工时

1. 在[员工管理](./app/employees)中添加测试员工，或下载模板后批量导入。
2. 在[项目管理](./app/projects)中创建一个进行中的项目。
3. 在[每日记工](./app/page.tsx)中选择项目、员工和日期，填写常规与加班小时，保存后核对明细。
4. 在[报表](./app/reports)中查看对应月份，或回到每日记工按日期范围导出明细。

## 构建与贡献

```sh
npm run lint
npm run build
npm run start
```

`npm run start` 使用上一步的构建产物，默认监听 3000 端口。也可用 [Dockerfile](./Dockerfile) 构建镜像，请在构建前核对公开的 API 地址。

提交 PR 时请说明影响的页面与验证步骤。涉及工时计算时，请附一组脱敏的日期、班次、加班时长和预期结果。历史改动见[更新日志](./CHANGELOG.md)。

## 开源协议

本项目代码采用 [MIT 许可证](./LICENSE)。
