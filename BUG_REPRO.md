# Bug Reproduction

## 包的性质

当前 test_model_fix 保存的是被测模型修复后的结果源码，不是初始含 Bug 源码。要复现原始缺陷，必须检出下面固定的 parent SHA；不要在当前修复结果源码上期待重新出现修复前失败。生成系统使用的可信验证补丁和完整验证日志仅在本地留存，不提交到结果分支。

## 问题现象

项目资料和算力都已齐备，但申请里引用的跨境线路已经停用，审核仍把项目标成 approved。请修复审批对线路可用性的检查，正常线路的审批路径要继续工作。

## 含 Bug 版本

- 仓库：11DingKing/wuxiang-ai-task-04
- 仓库地址：https://github.com/11DingKing/wuxiang-ai-task-04.git
- parent SHA：ea99fca11631b8ad1674ad333aba587d4f9cf1be

## 复现步骤

```bash
git clone -- https://github.com/11DingKing/wuxiang-ai-task-04.git bug-repro
cd bug-repro
git checkout --detach ea99fca11631b8ad1674ad333aba587d4f9cf1be
go test ./internal/hub -run ^TestAIApprovalRequiresRoute$ -count=1
```

## 双架构完整错误信息

### linux/amd64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/hub -run ^TestAIApprovalRequiresRoute$ -count=1
--- FAIL: TestAIApprovalRequiresRoute (0.00s)
    ai_service_test.go:113: expected unavailable route, got <nil>
FAIL
FAIL	wuxiangaihub/internal/hub	0.040s
FAIL

```

stderr：

```text
(empty)
```

### linux/arm64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/hub -run ^TestAIApprovalRequiresRoute$ -count=1
--- FAIL: TestAIApprovalRequiresRoute (0.00s)
    ai_service_test.go:113: expected unavailable route, got <nil>
FAIL
FAIL	wuxiangaihub/internal/hub	0.001s
FAIL

```

stderr：

```text
(empty)
```

## 通过条件

修复后，项目资料和算力都已齐备，但申请里引用的跨境线路已经停用，审核仍把项目标成 approved 应恢复为题面所要求的业务结果；固定定向命令 定向: go test ./internal/hub -run ^TestAIApprovalRequiresRoute$ -count=1 必须从 main 的失败变为通过，同时保留合法成功路径和资源、状态或审计不变量，相关回归与全量 Go 测试通过，不能删改或跳过测试。
