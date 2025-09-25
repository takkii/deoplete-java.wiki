### 環境構築

> use vim-plug, on Vim

```markdown
Plug 'takkii/deoplete-java'
Plug 'takkii/dict'
```

:PlugInstall

#### 環境変数(Windows)

```markdown
JAVA_TOOL_OPTIONS
-Dfile.encoding=UTF8
```

※ 上記設定をするとVimのLinterで文字化けしなくなる。

更新履歴: 2025/09/25🆙