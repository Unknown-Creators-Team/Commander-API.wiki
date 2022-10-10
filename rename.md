### renameとは
rename(リネーム)を使うことでプレイヤーの表示名を変更できます

### 使い方の例
プレイヤーの名前を変更する例<br>
`/tag Nano add "rename:Test Name"`<br><br>
こうすることでNanoの表示上のネームタグが「Test Name」に変更されます<br>

ネームタグを変更する<br>
`/tag "player" add "rename:New Name"`<br><br>

ネームタグの色を変更する<br>
`/tag "player" add "rename:§c{name}"`<br><br>

ネームタグにスコアボードを追加する<br>
`/tag "player" add "rename:{name} ([health])"`<br><br>

### 注意点
**チャットやメニューに表示される名前は変わりません**

### 変数の使い方
試しにname変数を使ってみましょう
`/tag Nano add "rename:Hi. {name}"`<br>
このようにすると、{name}の部分がコマンドの対象者の名前に変更されます<br>
コマンド実行後のネームタグは `Hi. Nano` となります

### 変数リスト
> name : コマンド対象者の名前が挿入されます<br>