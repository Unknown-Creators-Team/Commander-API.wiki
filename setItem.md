setItemを使用してプレイヤーにアイテムを渡します
## 使用例
### Notchにダイヤ剣を渡す
`/tag @s add "setItem:{'item': 'minecraft:diamond_sword'}"`<br><br>

### Notchのスロット2にダイヤ剣をセットする
`/tag @s add "setItem:{'item': 'minecraft:diamond_sword', 'slot': 2}"`<br><br>

### Notchのスロット2に鋭さ5と耐久力3がついたダイヤ剣をセットする
`/tag @s add "setItem:{'item':'minecraft:diamond_sword', 'slot':2, 'enchants': [{'name': 'sharpness', 'level': 5}, {'name': 'unbreaking', 'level': 3}]}"`<br><br>

### Notchのスロット2にデータ値が0の土を64個セットする
`/tag @s add "setItem:{'item': 'minecraft:dirt', 'amount': 64, 'data': 0, 'slot': 2}"`<br><br>

### Notchに名前がついた剣を渡す
`/tag @s add "setItem:{'item': 'minecraft:diamond_sword', 'name': '{name} の剣'}"`<br><br>
剣の名前
```
Notch の剣
```

## 変数
変数を使用すると元の名前を入れれたり、更にカスタマイズができます。
### name
元の名前を含ませます。<br>

### score:\<objective\>
スコアを含ませます。<br>

### tag:\<tagName\>
tagNameを含ませます。難しいので例を載せておきます。<br>
`/tag "Notch" add "rank:Admin"`<br>
`/tag "Notch" add "setItem:{'item': 'minecraft:diamond_sword', 'name': '{tag:rank:Admin} の剣'}"`<br>