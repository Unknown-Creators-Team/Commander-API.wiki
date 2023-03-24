1つのコマンドで複数のコマンドを実行します。

## 使用例
### functionのように使用する
```
/tag @s add "run:['tell @s This is tell','title @s title This is title','title @s actionbar This is actionbar','playsound note.bass']"
```
![image](https://cdn.discordapp.com/attachments/961976284232167445/1086718750352490647/image.png)

### スコアやタグを挿入して使用する
```
/tag @a[tag=Capi:blockBreak] add "run:['setblock {score:Capi:blockBreakX} {score:Capi:blockBreakY} {score:Capi:blockBreakZ} {tag:blockBreak}','tag @s remove Capi:blockBreak']"
```
![image](https://cdn.discordapp.com/attachments/961976284232167445/1088747862025842698/IMB_tFhnJU.gif)