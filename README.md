# ERPNext-Private-Log

本机 ERPNext（frappe_docker + ERPNext v15）运维巡检的私有观察日志。

- 站点：`node.tail79ecd6.ts.net`（`sites/localhost` 为指向同站点的 symlink）
- 部署：Docker Desktop 29.1.3（WSL2 Ubuntu-24.04）+ frappe/erpnext:v15.129.0 + mariadb:11.8
- 入口：Funnel `https://node.tail79ecd6.ts.net` → `http://127.0.0.1:8080`
- 巡检记录：`inspections/`

## 版本基线

| 日期 | ERPNext | Frappe | 镜像 |
| --- | --- | --- | --- |
| 2026-12-14 | 15.129.0 | 15.130.1 | frappe/erpnext:v15.129.0 |

## 约定

- 密钥（DB 密码、API Key/Secret、Gmail 应用专用密码）不入库，只写占位符。
- 巡检只读；修复需用户当场确认后执行。
