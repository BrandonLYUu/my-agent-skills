# my-agent-skills

在 macOS 或 Linux 上用软链接管理 Codex 用户级 Skill。需要 Python 3.9+ 和 Git。

## 快速开始

```bash
git clone https://github.com/BrandonLYUu/my-agent-skills.git
cd my-agent-skills
chmod +x skill
mkdir -p personal imported customized upstream
mkdir -p ~/.local/bin
ln -s "$PWD/skill" ~/.local/bin/skill
./skill list
./skill enable feature-development
```

确保 ~/.local/bin 在 PATH 中，或直接运行 ./skill。已有同名命令时先检查来源。新开 Codex 会话后试试「$feature-development 设计优惠券核销，只交付需求和验收条件」。

## 管理本地 Skill

```bash
skill new my-review
# 编辑 personal/my-review/SKILL.md 后启用
skill enable my-review
skill search review
skill disable my-review
skill doctor
skill profile coding --dry-run
skill profile coding
skill profile default
```

personal 存放原创，customized 存放定制版，imported 存放本地快照，upstream 存放上游仓库。上述目录内容默认被 Git 忽略。每个子目录包含 SKILL.md，name 和 description 用单行格式。新建项默认手动调用。skill update 对 upstream 下的独立 Git 仓库执行 fetch 和日志检查，需配置 origin 和跟踪分支。

## 场景

profiles 下的 default、coding、product、writing 是示例清单，使用声明名。仓库只附带 feature-development，第三方 Skill 需自行核实来源和许可后安装。切换场景会移除本仓库中不在目标集合的链接，跳过未安装项。若无匹配项则保持现状。新建项需要自行加入清单。外部工具管理的链接保持原样。
