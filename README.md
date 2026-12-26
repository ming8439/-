# AI 新视界｜内容生产 Skill 工作流

## 业务执行顺序（不是创建时间）
1. `x-ai-post-collector/` — Skill 1：采集X平台当日AI前沿内容
2. `douyin-audience-fit/` — Skill 2：验证国内抖音受众与选题价值
3. `ai-script-factcheck/` — Skill 4：追溯证据、核验事实、策划口播脚本和分镜
4. `douyin-quality-gate/` — Skill 5：统一质量验收；≥85分且无关键事实问题才交剪辑
5. **自动化剪辑与人工成片检查** — 按脚本、素材和分镜制作（非现有Skill）
6. **发布视频**
7. `douyin-video-review/` — Skill 3：发布后数据复盘，反馈下一轮（此目录尚未在仓库确认存在）

注意：Skill 3也可在第3–4步提供**历史视频**复盘建议，但对本次新视频的正式复盘必须在发布后执行。Skill 5不代替事实来源核查；无证据不得通过。
