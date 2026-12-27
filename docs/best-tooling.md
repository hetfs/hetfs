# 🧰 The Developer Tools I Rely On Daily

I don't use these because they're popular. I use them because they make me faster, more precise and more focused.

## ⚡ Editing and Terminal

| Tool | Why I use it |
|:---|:---|
| [**Neovim**](https://github.com/neovim/neovim) | Keyboard-driven, fast and deeply customizable |
| [**WezTerm**](https://github.com/wezterm/wezterm) | GPU-accelerated, cross-platform terminal with tabs and splits |

## 🔍 Navigation and Search

| Tool | Why I use it |
|:---|:---|
| [**fzf**](https://github.com/junegunn/fzf) | Fuzzy finding for files, commands and history |
| [**ripgrep**](https://github.com/BurntSushi/ripgrep) | Fast code search that respects `.gitignore` |
| [**Yazi**](https://github.com/sxyazi/yazi) | File management without leaving the terminal |
| [**zoxide**](https://github.com/ajeetdsouza/zoxide) | A smarter `cd` that learns where I go |

## ⚙️ Automation and Version Control

| Tool | Why I use it |
|:---|:---|
| [**Ansible**](https://github.com/ansible/ansible) | Repeatable, version-controlled environment setup |
| [**Git**](https://github.com/git/git) | Tracks changes and lets me undo mistakes |
| [**GitHub**](https://github.com) | Where I share, review and collaborate |

> [!TIP]
> If you set something up twice, automate it.

## 📝 Technical Writing

| Tool | Why I use it |
|:---|:---|
| [**GitHub Flavored Markdown**](https://github.github.com/gfm/) | My preferred format for READMEs, documentation and notes |
| [**Vale**](https://github.com/vale-cli/vale) | Lints prose against a style guide, like a code linter |

<details>
<summary><strong>My Vale starting setup</strong></summary>

Create `.vale.ini` in the project root:

```ini
StylesPath = .vale/styles
MinAlertLevel = suggestion
Packages = Google

[*.md]
BasedOnStyles = Vale, Google
```

Download the style package, then check a file:

```sh
vale sync
vale README.md
```

</details>

## 🚀 The Point

Good tools form a system that reduces friction, keeps me focused and grows with my work.

**What's in your daily workflow?** 👇
