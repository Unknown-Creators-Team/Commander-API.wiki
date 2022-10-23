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
[変数](https://github.com/191225/Commander-API/wiki/Variable) を使用することができます