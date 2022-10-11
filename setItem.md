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

