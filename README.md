# skills

　Claude Code で使用するスキルを保管するリポジトリである。各スキルは特定の作業に適用する規約を定めており、プロジェクトをまたいで同じ規約を適用するためにここで一元管理する。

## 収録スキル

| スキル | 適用する作業 | 規定する内容 |
| --- | --- | --- |
| [development-style](development-style/SKILL.md) | ソフトウェアの新規開発、機能追加、設計変更、不具合修正、リファクタリング及び検証 | 要求と構造の探索、要求の具体化、設計モデル、実装、検証、人間と AI の意思決定の分担 |
| [document-style](document-style/SKILL.md) | README、技術仕様書、設計書などの Markdown 文書の作成・改訂 | 読者と目的の特定、文書・節・段落の構成、文章・表・図の選択、文体・表記、執筆後の検証 |
| [git-workflow](git-workflow/SKILL.md) | Git リポジトリでの変更の開始・記録・統合・公開 | ブランチの命名、コミットの粒度とメッセージ、マージ、タグ、操作権限 |

## ディレクトリ構成

　リポジトリ直下にスキルごとのディレクトリを置く。各ディレクトリは `SKILL.md` を入口とし、詳細規約を `references/` に分割する。

```
.
├── development-style/
│   ├── SKILL.md
│   └── references/
├── document-style/
│   ├── SKILL.md
│   └── references/
└── git-workflow/
    ├── SKILL.md
    └── references/
```

　`SKILL.md` の冒頭には YAML front matter で `name` と `description` を記述する。Claude Code は `description` を読んで、そのスキルを適用する作業かどうかを判断する。

## 利用方法

　スキルのディレクトリを、Claude Code が読み込む場所に配置する。全プロジェクトで使用する場合は `~/.claude/skills/` に、特定のプロジェクトだけで使用する場合はそのプロジェクトの `.claude/skills/` に置く。

```sh
# 全プロジェクトで使用する場合（シンボリックリンクで本リポジトリの変更を反映する）
ln -s "$(pwd)/document-style" ~/.claude/skills/document-style

# 特定のプロジェクトだけで使用する場合
cp -R git-workflow /path/to/project/.claude/skills/
```

　コピーした場合は、本リポジトリでの更新が自動では反映されない。複数のプロジェクトで同じ版を使用し続けるには、シンボリックリンクで配置する。

## スキルの追加

　新しいスキルは、リポジトリ直下に `<スキル名>/SKILL.md` を作成して追加する。ディレクトリ名は front matter の `name` と一致させる。追加したスキルは「収録スキル」の表に記載する。
