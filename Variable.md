変数
## name - プレイヤー名を挿入します
### 使用例
`/tag "Notch" add "setItem:{'item': 'minecraft:diamond_sword', 'name': '{name} の剣'}"`<br><br>
剣の名前: 
```
Notchの剣
```

## nl - 改行を挿入します
### 使用例
`/tag "Notch" add "setItem:{'item': 'minecraft:diamond_sword', 'name': '{name} の剣{nl}v2'}"`<br><br>
剣の名前: 
```
Notchの剣
v2
```

## score - Notchの所持しているスコアを挿入します
### 使用例
`/tag "Notch" add "rename:{name}[{score:money}money]"`<br><br>
Notchの名前:
※Notchはmoneyを100持っているとする
```
Notch[100money]
```