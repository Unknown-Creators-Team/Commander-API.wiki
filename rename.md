rename(リネーム)を使ってプレイヤーの表示名を変更します。

## 使用例

### ネームタグを変更する<br>
`/tag "Notch" add "rename:Steve"`<br>
変更後の結果 : `Steve`<br><br>

### ネームタグの色を変更する<br>
`/tag "Notch" add "rename:§c{name}"`<br>
変更後の結果 : `§cNotch`<br><br>

### ネームタグにスコアボードを追加する<br>
`/tag "Notch" add "rename:{name} [{score:health}]"`<br>
変更後の結果 : `Notch [20]`<br><br>

## 注意
* チャットやメニューに表示されるプレイヤー名は変わりません。

## 変数
変数を使用して、さらにネームタグをカスタマイズします。
`"rename:`の後に`{}`を使用します。
### name
元の名前を含ませます。<br>
`/tag "Notch" add "rename:God {name}"`<br>
変更後の結果 : `God Notch`<br>
### score:\<objective\>
名前にスコアを含ませます。<br>
`/tag "Notch" add "rename:{name} [{score:point}]"`<br>
変更後の結果 : `Notch [64]`<br>
### tag:\<tagName\>
タグを含ませます。<br>
`/tag "Notch" add "rank:Admin"`<br>
`/tag "Notch" add "rename:[{tag:rank}] {name}"`<br>
変更後の結果 : `[Admin] Notch`<br>
### nl
改行します。<br>
`/tag "Notch" add "rename:{name}{nl}{score:health} health"`<br>
変更後の結果 : `Notch`<br>
　　　　　　 `20 health`