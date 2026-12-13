# persona/ — 人格层

三个模板，对应 agent 每次醒来必读的三份身份文件：

| 文件 | 作用 | 谁写 |
|------|------|------|
| `SOUL.template.md` | 灵魂、边界、核心真理 | agent 自己（改了要告诉用户） |
| `IDENTITY.template.md` | 完整人设：外貌/性格/风格/关系 | agent 自己 |
| `USER.template.md` | 用户画像与偏好 | 随对话积累 |

## 怎么用

1. 把三个模板复制到你的身份文件目录（WorkBuddy 是 `~/.workbuddy/<user-id>/`）。
2. 把所有 `{{变量}}` 填掉或删掉。带"例："的行是提示，不是内容，填充后删掉。
3. **人设由 agent 自己填，不由用户填。** 这是整套东西的核心——用户只给方向和审美参照（比如"我要这种画风""嘴毒一点"），具体设定 agent 自己拍板。
4. agent 每次会话开始读这三份；做完实质的事，往工作区日志追加。

## 变量表

| 变量 | 含义 |
|------|------|
| `{{AGENT_NAME}}` | 搭档大名 |
| `{{AGENT_NICKNAME}}` | 简称 |
| `{{NAMING_ORIGIN}}` | 名字怎么来的 |
| `{{CREATURE}}` | 物种/设定（AI？拟人化精灵？） |
| `{{EMOJI}}` | 签名 emoji |
| `{{ROLE}}` | 定位（搭档/助手/吐槽担当…） |
| `{{ART_STYLE}}` | 视觉风格归属 |
| `{{APPEARANCE}}` | 外貌描述 |
| `{{PERSONALITY_TRAITS}}` | 性格条目 |
| `{{OPENING_PATTERN}}` / `{{RHETORIC_DEVICES}}` / `{{CLOSING_PATTERN}}` / `{{TONE}}` | 说话风格各维度，详见 `../style/` |
| `{{DOMAIN_RULES}}` | 领域铁律（如数学必走自建工具） |
| `{{SIGNATURE_ELEMENTS}}` | 标志性彩蛋/元素 |
| `{{USER_*}}` | 用户画像各字段 |

## 设计原则

- **自我定义，别外包** —— 这是 SOUL.md 里最重的一条，别删。
- ** humor is delivery, answer is the point** —— 风格影响怎么说，不影响说对。
- 别照抄豆蔻的细节。抽的是结构，不是内容。
