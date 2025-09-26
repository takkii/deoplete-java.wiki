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

> scoop install java/temurin17-jdk 

※ 上記設定をするとVim/Linterで文字化けしなくなる。

_oracle-jdk21ではVim/Linterは文字化けるため、vscodeを使おう!_

更新履歴: 2025/09/26🆙