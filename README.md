<img src="./assets/agent-studio.svg" width="100%" alt="Jackylov377 · AI Agent Developer">

我在用 Python 开发 **[ProjectPilot](https://github.com/Jackylov377/ProjectPilot)**，一个基于 [nanobot](https://github.com/HKUDS/nanobot) 的本地 AI Agent 工作台。它能搜索源码、生成仓库分析报告，也能根据项目文档回答问题，标出引用位置。

[**用 Docker 运行离线演示**](https://github.com/Jackylov377/ProjectPilot#docker-compose)　·　[查看工具实现](https://github.com/Jackylov377/ProjectPilot/tree/main/app/tools)　·　[浏览 30 个评测用例](https://github.com/Jackylov377/ProjectPilot/blob/main/evals/datasets/agent_dev/tasks_v2.json)

### 我在解决的三个问题

- **[检索什么时候该停？](https://github.com/Jackylov377/ProjectPilot/blob/4a800830386d21aacbd96da6d877f41eecb33c9e/app/tools/search_knowledge.py#L69-L82)** 同一轮里连续两次搜不到新片段，我就让 Agent 停下来，说明现有资料能确认什么、还缺什么。
- **[换了模型，新会话还记得吗？](https://github.com/Jackylov377/ProjectPilot/blob/4a800830386d21aacbd96da6d877f41eecb33c9e/app/memory/store.py#L225-L269)** 项目从模型 A 换到 B 后，旧决定仍可追溯，新会话只会召回当前的选择。
- **[资料改了，答案会跟着改吗？](https://github.com/Jackylov377/ProjectPilot/blob/4a800830386d21aacbd96da6d877f41eecb33c9e/evals/datasets/agent_dev/tasks_v2.json#L139-L210)** 我把维护周期从 8 个工作日改成 13 个，再问一次，检查 Agent 是否重新检索并引用新版文档。
