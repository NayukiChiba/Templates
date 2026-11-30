# Git 提交规范

项目无单独约定时，提交信息采用 Conventional Commits 格式。以下细则适用于本模板。[Conventional Commits 规范](https://www.conventionalcommits.org/zh-hans/)

```text
<type>(<scope>): <主题>

<正文>

<页脚>
```

## 类型、范围和主题

- `type` 使用小写英文。新增功能用 `feat`，修复缺陷用 `fix`，文档变更用 `docs`，格式调整用 `style`，重构用 `refactor`，性能优化用 `perf`，测试变更用 `test`。构建、持续集成、维护和回退分别使用 `build`、`ci`、`chore` 和 `revert`。
- `scope` 可省略。填写时使用小写英文，表示受影响的模块或领域，例如 `config`、`docs` 或 `ci`。
- 主题默认使用中文，用一句话说明主要改动，不超过 50 字，末尾不加句号。

## 正文与页脚

- 正文默认使用中文，与主题之间空一行。使用 Markdown 列表，至少两项，每项一行。优先说明改动原因、行为变化和必要的实现细节。
- 页脚按需填写，与正文之间空一行。关联事项使用 `Closes #123` 或 `Refs #45` 等标记。破坏性变更以 `BREAKING CHANGE:` 开头，说明影响并给出适用的迁移方式。

## 完整提交示例

```text
fix(config): 修复相对路径解析错误

- 以配置文件所在目录为基准解析相对路径
- 增加从不同工作目录运行的测试用例

Refs #42
```

可使用多个 `-m` 参数分隔主题和正文。

```bash
git commit -m "fix(config): 修复相对路径解析错误" -m "- 以配置文件所在目录为基准解析相对路径
- 增加从不同工作目录运行的测试用例

Refs #42"
```

也可通过标准输入传入完整提交信息。

```bash
git commit -F - <<'MESSAGE'
fix(config): 修复相对路径解析错误

- 以配置文件所在目录为基准解析相对路径
- 增加从不同工作目录运行的测试用例

Refs #42
MESSAGE
```
