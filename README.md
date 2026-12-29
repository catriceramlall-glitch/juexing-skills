# 觉醒 · WorkBuddy 技能库

## AI 新个体俱乐部销售文案

**版本 1.0.0**  ·  [查看完整技能](./skills/ai-new-individual-sales/SKILL.md)  ·  [下载原始文件](https://raw.githubusercontent.com/catriceramlall-glitch/juexing-skills/main/skills/ai-new-individual-sales/SKILL.md)

写朋友圈、社群消息、私聊回复、口播稿和公众号文章，也可以按天排期。默认不报价。明确要求带价格时使用技能所列创始会员年费，赠品另行确认。

### 在 WorkBuddy 里说一句话

复制下面整行，发到 WorkBuddy 桌面版的新任务里。需要允许它访问 GitHub 和个人技能目录。若客户端提示确认，请先核对来源与目标路径。

```text
请帮我把 https://raw.githubusercontent.com/catriceramlall-glitch/juexing-skills/main/skills/ai-new-individual-sales/SKILL.md 安装到 WorkBuddy 的 ~/.workbuddy/skills/ai-new-individual-sales/SKILL.md，核对技能名和版本，已有同名文件就保留并提示我。
```

安装后重新打开 WorkBuddy，在「技能 → 已安装」中检查是否启用。新开一个任务试试这句。

```text
新个体文案，帮我写 3 条给普通上班族看的朋友圈。每条换一个真实工作场景，不带价格。
```

### 也可以用电脑命令安装

上面和下面任选一种即可。电脑命令只下载 1.0.0 的文字文件，校验内容后写入个人技能目录。无需 Git 或管理员权限，不运行网上的脚本，不覆盖已有文件。

**Windows** 打开 PowerShell，复制整行并回车。

```powershell
& { $ErrorActionPreference='Stop'; $d="$HOME/.workbuddy/skills/ai-new-individual-sales"; $f="$d/SKILL.md"; if(Test-Path -LiteralPath $f){'Already exists. No changes.';return}; $b=(New-Object Net.WebClient).DownloadData('https://raw.githubusercontent.com/catriceramlall-glitch/juexing-skills/main/skills/ai-new-individual-sales/SKILL.md'); if([BitConverter]::ToString([Security.Cryptography.SHA256]::Create().ComputeHash($b)).Replace('-','') -ne '2b124ec4ea35069ce46b9172a972cffeb5feeb2e902f3bb33fe20d23916e0d57'){throw 'Invalid download'}; [IO.Directory]::CreateDirectory($d) | Out-Null; $s=[IO.File]::Open($f,'CreateNew'); try{$s.Write($b,0,$b.Length)}finally{$s.Dispose()}; 'Installed. Restart WorkBuddy.' }
```

**macOS** 打开终端，复制整行并回车。

```sh
(set -eu; d="$HOME/.workbuddy/skills/ai-new-individual-sales"; f="$d/SKILL.md"; if [ -e "$f" ]; then echo "Already exists. No changes."; exit 0; fi; t=$(mktemp); trap 'rm -f "$t"' EXIT; curl -fsSL 'https://raw.githubusercontent.com/catriceramlall-glitch/juexing-skills/main/skills/ai-new-individual-sales/SKILL.md' -o "$t"; openssl dgst -sha256 < "$t" | grep -q '2b124ec4ea35069ce46b9172a972cffeb5feeb2e902f3bb33fe20d23916e0d57$' || { echo 'Invalid download'; exit 1; }; mkdir -p "$d"; set -C; cat "$t" > "$f"; echo "Installed. Restart WorkBuddy.")
```

### 遇到问题

- 提示 `Already exists` 表示已有同名文件，本次没有改动。先确认现有版本，有自己的修改请先备份。
- 提示 `Invalid download` 或网络错误时请停止，检查网络和仓库版本。不要把网页报错内容保存成技能。
- 也可以把上方的原始文件另存为 `SKILL.md`，在 WorkBuddy 的「技能 → 添加技能 → 上传技能」中导入。不要把整个仓库的压缩包当作单个技能上传。
- 使用前请核对当前的活动价格、权益、赠品和截止日期。请勿把客户隐私、内部文件或账号密码上传到公开仓库。
