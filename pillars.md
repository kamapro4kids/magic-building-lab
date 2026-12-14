# 柱を立てよう！

### @explicitHints 1

### @hideDone true

## 背のちがう3本の柱

大工さんの魔法は、柱の高さがバラバラ。まずは何も変えず、緑の **▶** → **T** → **run** で試そう。どの柱がいちばん高いかな？

### ~ tutorialhint

「範囲の終わり」のまん中が高さの目印。下から1段目がスタートだよ。3つの終わりは上から 1、3、6 だね。

```blocks
player.onChat("run", function () {
    blocks.fill(PLANKS_DARK_OAK, world(7, 1, 20), world(7, 1, 20), FillOperation.Replace)
    blocks.fill(PLANKS_DARK_OAK, world(5, 1, 18), world(5, 3, 18), FillOperation.Replace)
    blocks.fill(PLANKS_DARK_OAK, world(3, 1, 16), world(3, 6, 16), FillOperation.Replace)
})
```

## 数字を2つだけ直そう

**C** でコードに戻ろう。いちばん高い柱に合わせて、3本とも **6段** にしたいよ。「範囲の終わり」のまん中だけを直そう。

### ~ tutorialhint

1本目を直した見本だよ。2本目も同じように直せるかな？ 「範囲の始まり」は変えないよ。

```blocks
player.onChat("run", function () {
    blocks.fill(PLANKS_DARK_OAK, world(7, 1, 20), world(7, 6, 20), FillOperation.Replace)
    blocks.fill(PLANKS_DARK_OAK, world(5, 1, 18), world(5, 3, 18), FillOperation.Replace)
    blocks.fill(PLANKS_DARK_OAK, world(3, 1, 16), world(3, 6, 16), FillOperation.Replace)
})
```

## 屋根を支えられるかな？

緑の **▶** → **T** → **run** 。3本のてっぺんがそろったら成功！ 先生に「どの数字を変えたか」を教えてね。

### ~ tutorialhint

終わりのまん中は全部 6。両はしの数字は、柱を立てる場所だよ。

```blocks
player.onChat("run", function () {
    blocks.fill(PLANKS_DARK_OAK, world(7, 1, 20), world(7, 6, 20), FillOperation.Replace)
    blocks.fill(PLANKS_DARK_OAK, world(5, 1, 18), world(5, 6, 18), FillOperation.Replace)
    blocks.fill(PLANKS_DARK_OAK, world(3, 1, 16), world(3, 6, 16), FillOperation.Replace)
})
```

```template
player.onChat("run", function () {
    blocks.fill(PLANKS_DARK_OAK, world(7, 1, 20), world(7, 1, 20), FillOperation.Replace)
    blocks.fill(PLANKS_DARK_OAK, world(5, 1, 18), world(5, 3, 18), FillOperation.Replace)
    blocks.fill(PLANKS_DARK_OAK, world(3, 1, 16), world(3, 6, 16), FillOperation.Replace)
})
```
