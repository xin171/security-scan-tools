# security-scan-tools
存放安全扫描自动化 GitHub Actions Workflow，当前提供 Trivy 外部仓库源码扫描流水线。

## 工作流列表
- `scan-external.yml`：外部仓库 Trivy 安全扫描
  - 触发方式：手动 workflow_dispatch
  - 能力：输入目标仓库地址，可选指定 monorepo 子目录
  - 扫描器：Trivy（只检测 CRITICAL / HIGH 级别漏洞）
  - 输出：
    1. SARIF 报告上传至本仓库 Security → Code scanning 面板查看告警
    2. SARIF 原始文件保存为 Artifact，保留14天，支持下载

## 使用方法
1. 进入仓库 Actions
2. 选择【外部仓库安全扫描】
3. 点击 `Run workflow`
    - repo_url：必填，目标仓库地址，如 `https://github.com/xxx/xxx.git`
    - subdirectory：选填，只扫描仓库内某个子目录，例如 `packages/app`，为空扫描整个仓库
4. 等待任务执行完成
5. 查看结果：
   - 网页告警：Security → Code scanning
   - 原始报告：本次运行的 Artifact `security-report`

## 私有仓库扫描说明
如果要扫描私有仓库：
1. 生成具备 `repo` 权限的 GitHub PAT
2. 在本仓库 Secrets 新建：`TARGET_REPO_TOKEN`，填入 PAT
3. 修改 `scan-external.yml`，取消下面这一行注释
```yaml
token: ${{ secrets.TARGET_REPO_TOKEN }}
