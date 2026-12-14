# 壁を建てよう！

### @explicitHints 1

### @hideDone true

## 風の通り道を探そう

緑の **▶** → **T** → **run** 。白いかべを見て、すきまは上と横のどちらにあるかな？ **C** で戻ろう。

### ~ tutorialhint

白い羊毛を並べる命令が3つ。まん中の命令だけ「終わり」の高さがちがうよ。

```blocks
player.onChat("run", function () {
    blocks.fill(WOOL, world(-8, 1, 778), world(-14, 5, 778), FillOperation.Replace)
    blocks.fill(WOOL, world(-2, 1, 782), world(2, 2, 782), FillOperation.Replace)
    blocks.fill(WOOL, world(8, 1, 778), world(14, 5, 778), FillOperation.Replace)
})
```

## 上にあと何段？

低いかべは今2段。両側のかべは5段だよ。**あと何段足すか** と **最後の高さ** をそれぞれ考えて、数字を1つ直そう。

### ~ tutorialhint

足りないのは3段。でも「終わり」に入れるのは、いちばん上の高さだよ。

```blocks
player.onChat("run", function () {
    blocks.fill(WOOL, world(-8, 1, 778), world(-14, 5, 778), FillOperation.Replace)
    blocks.fill(WOOL, world(-2, 1, 782), world(2, 2, 782), FillOperation.Replace)
    blocks.fill(WOOL, world(8, 1, 778), world(14, 5, 778), FillOperation.Replace)
})
```

## 風を止めよう

緑の **▶** → **T** → **run** 。白いかべの上がそろったら成功！ どの数字が高さを決めたか指さしてみよう。

### ~ tutorialhint

2つ目の命令で、終わりのまん中を 2 から 5 にしたよ。

```blocks
player.onChat("run", function () {
    blocks.fill(WOOL, world(-8, 1, 778), world(-14, 5, 778), FillOperation.Replace)
    blocks.fill(WOOL, world(-2, 1, 782), world(2, 5, 782), FillOperation.Replace)
    blocks.fill(WOOL, world(8, 1, 778), world(14, 5, 778), FillOperation.Replace)
})
```

```template
player.onChat("run", function () {
    blocks.fill(WOOL, world(-8, 1, 778), world(-14, 5, 778), FillOperation.Replace)
    blocks.fill(WOOL, world(-2, 1, 782), world(2, 2, 782), FillOperation.Replace)
    blocks.fill(WOOL, world(8, 1, 778), world(14, 5, 778), FillOperation.Replace)
})
```
