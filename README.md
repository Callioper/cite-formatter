# cite-formatter

Claude Code skill for formatting academic citations in **CNU style** (《外国文学评论》注释体例，2024修订版).

## Features

- 规范脚注与参考文献为 CNU《外国文学评论》体例（2024修订版）
- 支持中英文文献（专著、期刊、学位论文、析出文献、网络文献等）
- 连接 Zotero MCP 自动查询精确元数据
- 支持文件直接读写（.md / .txt）或文本粘贴
- 歧义候选条目由用户确认，不自动猜测
- 自动识别再次引证并输出简化格式

## Installation

### With Claude Code plugin system

```
/plugin install https://github.com/Callioper/cite-formatter
```

### Manual

Copy the `skills/cite-formatter/` directory to `~/.claude/skills/`.

## Zotero MCP Setup (optional but recommended)

Install [zotero-mcp](https://github.com/54yyyu/zotero-mcp), then add to Claude Code:

```
claude mcp add --scope user --transport http zotero-mcp http://127.0.0.1:23120/mcp
```

The skill works without Zotero but will ask you to supply missing metadata manually.

## Usage

**Natural language trigger:**
```
帮我规范这篇文章的参考文献格式
帮我格式化 D:\paper\draft.md 里的脚注
这条注释格式对吗？
```

**Slash command:**
```
/cite-formatter
```

## Citation Style

Based on the 《外国文学评论》editorial guidelines (2024 revised edition) and the `cnu.csl` style file.

**Chinese book:**
```
赵景深：《文坛忆旧》，上海：北新书局，1948年，第43页。
```

**English journal article:**
```
Heath B. Chamberlain, "On the Search for Civil Society in China," *Modern China*, vol. 19, no. 2 (April 1993), pp. 199-215.
```

**Subsequent citation:**
```
赵景深：《文坛忆旧》，第24页。
```

## License

MIT
