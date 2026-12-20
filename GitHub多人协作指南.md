# GitHub 多人协作指南

适用于「异构模态生成与思维链建模」课程项目 · [lqy77777/tang-tu-liu](https://github.com/lqy77777/tang-tu-liu)

**建议约定：每个任务开一个分支，完成后发起合并请求（Pull Request，简称 PR），请另一位组员检查，再合并进 `main`。** 这样大家可以同时工作，也能在合并前发现问题。

| 你要做什么 | 从哪里开始 |
| --- | --- |
| 邀请组员、分配任务 | [1. 仓库负责人准备](#owner) |
| 第一次把项目下载到电脑或 AutoDL | [2. 组员首次配置](#setup) |
| 开始任务、提交并上传修改 | [3. 日常开发](#work) |
| 请别人检查、合并、同步 | [4. 审查与合并](#review) |
| 两个人改了同一个地方 | [5. 解决冲突](#conflict) |
| 安装 Python 包、同步环境 | [6. 用 uv 管理依赖](#uv) |
| 判断哪些文件可以上传、排查报错 | [7. 提交前检查](#check) · [8. 常见问题](#faq) |

<a id="owner"></a>

## 1. 仓库负责人准备

1. 在[仓库设置](https://github.com/lqy77777/tang-tu-liu/settings/access)中选择 **Settings → Collaborators → Add people**，按 GitHub 用户名邀请组员。每位组员用自己的账号接受邀请。
2. 确认课程是否允许公开作业。公开仓库允许任何人下载已提交的文件和历史记录，直接推送仍需写入权限。如需仅限小组访问，由负责人在 **Settings → General → Danger Zone** 中调整可见性。
3. 在 [Issues](https://github.com/lqy77777/tang-tu-liu/issues) 里按任务分工。每个任务写明负责人、交付内容和验收方法。比如「补充实验记录模板，包含数据集、评价指标和运行命令」。
4. 建议为 `main` 设置分支保护或规则集，要求通过 PR 合并并至少有一人批准。若未启用，小组仍可按本文流程协作，但 GitHub 可能允许有写权限的人直接推送到 `main`。

**分工示例**：一位组员在 `feat/data-loader` 开发数据读取，另一位在 `docs/experiment` 编写实验记录。多人都要改同一个文件时，先约定各自负责的部分。仓库中的 `.ppt` 任务书建议保留原件，另建汇报稿，指定一人负责整合。

<a id="setup"></a>

## 2. 组员首次配置

每台新电脑或新服务器单独检查一次。以下命令适用于 macOS、Linux 和 Git Bash。仅复制代码块中的命令，不用输入终端前面的用户名或 `%`。

### 配置提交署名

先查看当前设置，已有合适的署名和邮箱就跳过修改。

```bash
git config --global user.name
git config --global user.email
```

如需修改，先把示例值换成自己的信息。`--global` 会影响当前系统用户的所有仓库。共享服务器上请进入项目后去掉 `--global`，并尽量使用独立的系统账号。

```bash
git config --global user.name "你的署名"
git config --global user.email "你的邮箱"
```

署名可以和 GitHub 用户名不同。若希望 GitHub 关联提交，请使用[已验证的邮箱或 GitHub 提供的 noreply 地址](https://github.com/settings/emails)。邮箱会写进提交历史。**署名不能授予推送权限。**

### 登录并下载项目

本文使用 HTTPS。若已能正常推送，跳过登录。已安装 GitHub CLI（`gh`）的组员可以先执行 `gh auth status`。尚未登录时运行以下命令，选择 GitHub.com、HTTPS 和浏览器授权，并允许 Git 使用该凭据。

```bash
gh auth login
```

在准备存放项目的父目录执行一次以下命令。**如果当前文件夹已经关联这个仓库，跳过克隆，直接检查连接。**

```bash
git clone https://github.com/lqy77777/tang-tu-liu.git
cd tang-tu-liu
```

在项目目录检查连接。

```bash
git remote -v
git status -sb
```

确认 `origin` 指向 `lqy77777/tang-tu-liu`。`main...origin/main` 表示本地主分支正在跟踪远程主分支。公开仓库能克隆成功，也可能没有推送权限。

> 用 SSH 登录 AutoDL 只证明你能访问那台服务器。在服务器上推送到 GitHub 仍需可用的 GitHub 凭据。不要把私人令牌、私钥或带令牌的仓库地址发给组员。

<a id="work"></a>

## 3. 日常开发

下面以「添加实验记录」为例。实际开发时，把示例分支名、文件路径和提交说明换成自己的。除了首次克隆，以下命令都在项目根目录运行。

### 第一步：从最新的 main 创建任务分支

先运行 `git status`。若有未提交的修改，先确认它们属于哪个任务，保存到相应分支再继续。

```bash
git switch main
git pull --ff-only origin main
git switch -c docs/experiment
```

`--ff-only` 会在本地和远程各有独立提交时停下，避免意外合并。已有本地分支时，直接用 `git switch docs/experiment`，无需重复创建。

### 第二步：编辑文件，检查后提交

例如，在编辑器中新建 `docs/experiment.md`，写入数据集名称、运行命令和评价指标，保存后执行以下命令。

```bash
git status --short
git add docs/experiment.md
git diff --cached
```

检查暂存区的内容。若进入分页视图，按 `q` 退出。如果误加了文件，可用 `git restore --staged docs/experiment.md` 取消暂存，保留本地文件。确认无误后提交并推送。

```bash
git commit -m "添加实验记录模板和评价指标"
git push -u origin docs/experiment
```

| 命令 | 做了什么 |
| --- | --- |
| `git add` | 选中本次提交要包含的修改 |
| `git commit` | 在本地分支保存一个版本 |
| `git push` | 将本地提交上传到 GitHub 对应分支 |
| `git pull` | 下载远程更新并整合到当前分支 |

首次推送时 `-u` 建立跟踪关系。以后继续改这个分支，重复检查、暂存、提交，然后执行 `git push` 即可。此时 `main` 仍然保持原样。

<a id="review"></a>

## 4. 审查与合并

**提交者**打开 [Pull requests](https://github.com/lqy77777/tang-tu-liu/pulls)，选择 **New pull request**。核对目标分支 **base = main**，来源分支 **compare = docs/experiment**。查看文件差异，点击 **Create pull request**，在 Reviewers 中邀请一位组员。

可以复制这份 PR 描述，按实际情况填写。

```markdown
## 本次修改
添加实验记录模板，统一数据集、运行命令和评价指标的填写方式。

## 如何验证
打开 docs/experiment.md，确认三项信息都有填写示例。

## 需要重点检查
请确认评价指标是否符合任务书要求。
```

如果有对应 Issue，可在描述中写 `Closes #12`，把 12 换成实际编号。PR 合并到默认分支时，GitHub 会自动关闭关联的 Issue。

**审查者**在 **Files changed** 查看差异，按描述复查。需要修改时用 **Request changes** 留下具体建议。提交者在原分支继续提交并推送，原 PR 会自动更新。确认通过后选择 **Approve**，由约定的合并人点击 **Merge pull request** 并确认。

**合并后**，组员在工作区干净时同步本地主分支。

```bash
git switch main
git pull --ff-only origin main
```

若项目已有 `uv.lock`，再运行 `uv sync --locked`。确认自己的任务分支已合并且没有额外提交后，可执行 `git branch -d docs/experiment` 清理本地分支。若 Git 拒绝删除，先核对提交，不要急着强制删除。

<a id="conflict"></a>

## 5. 解决冲突

假设你在任务分支写了「评价指标：准确率」，另一位组员在 `main` 的同一行写了「评价指标：F1」。Git 无法自动确定要保留哪一项。先提交当前工作，确认 `git status` 显示工作区干净，再将最新的主分支合入任务分支。

```bash
git switch docs/experiment
git fetch origin
git merge origin/main
```

如果合并成功，检查结果后执行 `git push`。若提示 `CONFLICT`，执行 `git status` 找出冲突文件。打开文件，可能看到以下标记。

```text
<<<<<<< HEAD
评价指标：准确率
=======
评价指标：F1
>>>>>>> origin/main
```

上半段来自当前任务分支，下半段来自远程主分支。与组员确认两项都需要后，将整段替换为「评价指标：准确率、F1」，删除三行冲突标记并保存。逐一处理所有冲突文件，然后检查并提交。

```bash
git add docs/experiment.md
git status
git diff --cached
git commit -m "合并主分支，保留准确率和 F1 两项指标"
git push
```

如果还在合并过程中，暂时无法确定如何处理，可用 `git merge --abort` 退出本次合并，先和组员确认。不要用 `git push --force` 覆盖他人的提交。

<a id="uv"></a>

## 6. 用 uv 管理依赖

**仓库还没有 `pyproject.toml` 和 `uv.lock` 时，组员可先跳过本节。** 团队决定采用 uv 后，由一位组员在单独的任务分支初始化一次。下面以项目需要 NumPy 为例，包名按实际需要替换。

```bash
git switch main
git pull --ff-only origin main
git switch -c chore/uv-init
uv init --name tang-tu-liu
uv add numpy
git status --short
```

检查生成的文件，按第 3、4 节提交并发起 PR。其他人无需重复初始化。

| 文件 | 是否提交 | 用途 |
| --- | --- | --- |
| `pyproject.toml` | 提交 | 查看直接依赖和支持的 Python 版本 |
| `uv.lock` | 提交 | 锁定依赖解析结果，供组员同步 |
| `.python-version` | 如果团队统一 Python 版本则提交 | 指定开发用的 Python 版本 |
| `.venv/`、`.uv-cache/` | 忽略 | 本机安装的包和缓存，可能占用数 GB |

组员安装 [uv](https://docs.astral.sh/uv/getting-started/installation/) 后，在已拉取最新代码的项目目录运行以下命令。

```bash
uv sync --locked
```

uv 会根据锁文件准备本地环境并下载所需的包。若依赖声明和锁文件不一致，命令会报错，方便发现漏交的修改。需要新增依赖时，用 `uv add pandas` 等命令，把更新的 `pyproject.toml` 和 `uv.lock` 一起提交。若锁文件冲突，先合并双方的依赖声明，再用 `uv lock` 重新生成并检查结果。

Mac 和 AutoDL 的 GPU 环境不同。涉及 PyTorch 时，在实验记录中写明设备、PyTorch 版本及适用的 CUDA 版本，并在目标机器上验证。uv 不会安装系统显卡驱动。

<a id="check"></a>

## 7. 提交前检查

- [ ] 用 `git status -sb` 确认当前是自己的任务分支。
- [ ] 用 `git diff --cached` 检查即将提交的内容，并核对新增文件名和大小。
- [ ] 排除 `.env`、API 密钥、私钥、个人信息和无权公开的数据。检查 Notebook 的输出单元格。
- [ ] 确认数据集、模型权重、训练检查点和日志的存放位置。大文件优先放在团队有权限访问的存储中，仓库记录下载方式、版本和放置路径。
- [ ] 运行与本次改动相关的测试或示例，把实际结果写入 PR。未能测试的部分明确说明。

当前项目的 `.gitignore` 已忽略 `.venv/`、`.env` 等文件，**没有默认排除所有模型权重和数据集**。可用 `git check-ignore -v 路径` 检查某个未跟踪文件匹配的规则。已经被 Git 跟踪的文件不会因新增忽略规则而自动停止跟踪。

如果密钥已被推送，立即撤销或轮换该密钥，通知负责人，再按 [GitHub 敏感数据清理指南](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository) 处理历史记录。仅在最新提交里删除文件仍会留下历史副本。

<a id="faq"></a>

## 8. 常见问题

| 现象 | 先这样处理 |
| --- | --- |
| `not a git repository` | 用 `pwd` 确认位置，进入已克隆的项目目录。无需重新 `git init`。 |
| `no upstream branch` | 用 `git branch --show-current` 确认正在自己的任务分支上，再执行 `git push -u origin HEAD`。 |
| 能下载，推送时报 403 | 检查 `git remote -v`、实际使用的账号和邀请状态。若使用 GitHub CLI，运行 `gh auth status`。 |
| 推送提示 `non-fast-forward` | 远程分支可能有新提交。先 `git fetch origin`，在自己的任务分支检查并合并对应的远程分支，例如 `git merge origin/docs/experiment`，验证后再推送。 |
| 在 main 上写了代码，还没提交 | 直接 `git switch -c feat/my-task` 创建新分支，确认修改都在，再暂存、提交。 |
| 推送成功，仓库首页没变化 | 首页通常显示 `main`。切换到任务分支查看，或检查 PR 是否已经合并。 |

### 官方参考

[邀请协作者](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/repository-access-and-collaboration/inviting-collaborators-to-a-personal-repository) · [GitHub 分支协作流程](https://docs.github.com/en/get-started/using-github/github-flow) · [命令行解决冲突](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/addressing-merge-conflicts/resolving-a-merge-conflict-using-the-command-line) · [uv 锁定和同步依赖](https://docs.astral.sh/uv/concepts/projects/sync/)
