# 魔法の基本練習

### @explicitHints 1

### @hideDone true

## 右の魔法を、左にも！

足もとを草ブロックでかこもう。右に置く命令がひとつあるよ。これを右クリックして **複製** し、run の中につなごう。左に置くには「右 1」をどう変える？

### ~ tutorialhint

右と左は反対だね。ふたつ目だけ「右 −1」にしよう。マイナスは数字の前に半角で入れるよ。

```blocks
player.onChat("run", function () {
    blocks.place(GRASS, posCamera(1, 0, 0))
    blocks.place(GRASS, posCamera(-1, 0, 0))
})
```

## 前と後ろにも置こう

あと2つ複製して、全部で4つにしよう。新しい2つは「右」を **0** にして、「前」の数字で前と後ろを作ろう。

### ~ tutorialhint

「前 1」の反対は「前 −1」。上は全部 0 のまま。見本とくらべてみよう。

```blocks
player.onChat("run", function () {
    blocks.place(GRASS, posCamera(1, 0, 0))
    blocks.place(GRASS, posCamera(-1, 0, 0))
    blocks.place(GRASS, posCamera(0, 0, 1))
    blocks.place(GRASS, posCamera(0, 0, -1))
})
```

## 十字のまんなかに立とう

その場から動かずに、緑の **▶** を押そう。**T** キーでチャットを開き、半角で **run** と送ってね。前後左右の4か所に草が出たかな？

### ~ tutorialhint

3か所しか出なかったら、同じ場所に2回置いていないかな？ 右と前の数字を見くらべよう。

```blocks
player.onChat("run", function () {
    blocks.place(GRASS, posCamera(1, 0, 0))
    blocks.place(GRASS, posCamera(-1, 0, 0))
    blocks.place(GRASS, posCamera(0, 0, 1))
    blocks.place(GRASS, posCamera(0, 0, -1))
})
```

```template
player.onChat("run", function () {
    blocks.place(GRASS, posCamera(1, 0, 0))
})
```
