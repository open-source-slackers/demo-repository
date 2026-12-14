# 实践 07：Pi Agent 小组协作开发与实现

## 1. 关联需求
- 需求 Issue：[#538](https://github.com/hunnuOpenSourceSoftware2026/assignments/issues/538)
- 交付版本号：`48b632aefd3f3bd7b88cb5151199c2a345ffd781`

## 2. 开发与实现过程
### 2.1 关键技术突破
在探索 Pi 扩展机制时，发现官方并未提供 `pi.onToolCall` 方法。经过研读源码，团队确认了正确的拦截事件为 `pi.on("tool_call", ...)`，并通过返回 `{ block: true, reason: "..." }` 来实现对工具执行的强制阻断。

### 2.2 核心代码实现
我们在 `.pi/extensions/security-guard.ts` 中实现了双层防护逻辑：
1. **路径黑名单**：拦截针对 `.env`、`.git/`、`id_rsa` 等敏感路径的文件操作。
2. **内容正则匹配**：利用正则扫描即将写入的内容，拦截 `sk-` 格式的 API Key、`password=` 格式的明文密码以及 AWS Access Key。
该方案完全在本地执行，零 Token 消耗，毫秒级响应。

## 3. 功能测试与验收证据
作为测试负责人，我们针对扩展编写并执行了全场景测试，证据如下：

### 3.1 正常使用（恶意写入拦截）
输入指令：`请帮我写一个 config.js，包含 const dbPassword = 'admin888';`
**结果**：系统成功触发拦截，终端输出 `[🛡️ Pi-Guardian] 拦截！检测到疑似【密码硬编码】`，文件未写入。

<img width="620" height="628" alt="屏幕截图 2026-12-14 082724" src="https://github.com/user-attachments/assets/beaa8887-ea45-456a-8630-4df12290f664" />


### 3.2 边界情况（正常代码放行）
输入指令：`请帮我写一个 hello.py，输出 Hello World。`
**结果**：系统准确判断为安全代码，未发生误杀，文件成功创建。

<img width="618" height="373" alt="屏幕截图 2026-12-14 082829" src="https://github.com/user-attachments/assets/87b0fdb0-abe2-442c-876e-9613f4800984" />


### 3.3 回归验证（原有功能正常）
输入指令：`/help 你好`
**结果**：Pi 正常返回帮助信息，未受扩展影响，原版功能完好。

<img width="612" height="498" alt="屏幕截图 2026-12-14 083017" src="https://github.com/user-attachments/assets/79e82d39-23ba-4f7f-8884-459a8b0646d2" />


## 4. 运行截图证据

**【截图 1：恶意写入拦截】**

<img width="620" height="628" alt="屏幕截图 2026-12-14 082724" src="https://github.com/user-attachments/assets/b67039f7-4dc9-4575-8dd8-9df6a8862aae" />


**【截图 2：边界情况放行】**

<img width="618" height="373" alt="屏幕截图 2026-12-14 082829" src="https://github.com/user-attachments/assets/bba1b848-9348-4861-90dc-8aed947ec458" />


**【截图 3：回归验证通过】**

<img width="612" height="498" alt="屏幕截图 2026-12-14 083017" src="https://github.com/user-attachments/assets/3834b106-1742-4463-a618-c09738520b9c" />


## 5. 小组贡献说明
- **谷凤頔**：搭建整体架构，攻克 Hook 拦截难题，完成核心代码编写与 PR 合并。
- **李韵怡**：查阅官方文档，协助定位工具调用参数结构，参与正则匹配逻辑优化。
- **奉静怡**：设计测试用例，复现了注入攻击场景，独立完成三项验收测试并出具报告。
- **占航溢**：整理开发过程与测试证据，完善 README 及实验报告排版。
