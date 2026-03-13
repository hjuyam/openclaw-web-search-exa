# openclaw-web-search-exa（Exa 免费联网搜索 Skill）

这是一个可以直接分享/复用的 **OpenClaw Skill 仓库**：让你的 OpenClaw 具备 **免费联网搜索** 能力（基于 Exa 的 MCP 服务 + mcporter 调用）。

适合小白：不需要你理解 MCP / mcporter 的细节，也不需要你手动装一堆东西。

---

## 你能得到什么

安装后，你可以直接对 OpenClaw 说：

- “帮我联网查一下 XXX，给出来源链接”
- “帮我找一下某个库/接口的代码示例”
- “简单调研一下某家公司/产品”

OpenClaw 会在合适的时候自动使用 Exa 来完成检索。

---

## 安装（一句话）

**把本仓库地址发给你的 OpenClaw，让你的龙虾执行安装。**

（就是把 GitHub 链接丢给它，然后说“安装这个 skill”。）

---

## 仓库里有什么

- `exa-web-search-free/`：skill 源目录
- `dist/exa-web-search-free.skill`：已打包好的 `.skill` 文件（可用于导入/分发）

---

## 常见问题（可选看）

### 1) 需要 Exa API Key 吗？
默认不需要。

### 2) 如果安装后还是“搜不到/连不上”？
通常是网络访问不到：`https://mcp.exa.ai/mcp`，或者运行环境缺少 `mcporter`。把报错信息贴给 OpenClaw 让它排查即可。

---

## 致谢

- Exa MCP server： https://github.com/exa-labs/exa-mcp-server
- Exa Docs： https://exa.ai/docs
