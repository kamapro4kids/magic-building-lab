# 梁を渡そう！

### @explicitHints 1

### @hideDone true

## とどかないのはどこ？

まずは 緑の **▶** → **T** → **run** 。3本のはりのうち、柱までとどいていないのはどれ？ **C** で戻ろう。

### ~ tutorialhint

上から順に、左・まん中・右のはりだよ。右は 8 から 10 まで。何個の板が並ぶかな？

```blocks
player.onChat("run", function () {
    blocks.fill(PLANKS_DARK_OAK, world(-8, 5, 520), world(-14, 5, 520), FillOperation.Replace)
    blocks.fill(PLANKS_DARK_OAK, world(-2, 5, 516), world(2, 5, 516), FillOperation.Replace)
    blocks.fill(PLANKS_DARK_OAK, world(8, 5, 520), world(10, 5, 520), FillOperation.Replace)
})
```

## 鏡のようにそろえよう

左は −8 から −14 まで。右は 8 からどこまでかな？ 3つ目の命令の「終わり」にある **10** だけ変えよう。

### ~ tutorialhint

左はマイナスの方向に6進むよ。右はプラスの方向に6進めば、同じ長さになるね。

```blocks
player.onChat("run", function () {
    blocks.fill(PLANKS_DARK_OAK, world(-8, 5, 520), world(-14, 5, 520), FillOperation.Replace)
    blocks.fill(PLANKS_DARK_OAK, world(-2, 5, 516), world(2, 5, 516), FillOperation.Replace)
    blocks.fill(PLANKS_DARK_OAK, world(8, 5, 520), world(10, 5, 520), FillOperation.Replace)
})
```

## すきまをチェック

緑の **▶** → **T** → **run** 。左右のはりが柱につながったかな？ まん中のはりは左右より何個短い？

### ~ tutorialhint

右は 8 から 14 で7個。まん中は −2、−1、0、1、2 の5個だよ。

```blocks
player.onChat("run", function () {
    blocks.fill(PLANKS_DARK_OAK, world(-8, 5, 520), world(-14, 5, 520), FillOperation.Replace)
    blocks.fill(PLANKS_DARK_OAK, world(-2, 5, 516), world(2, 5, 516), FillOperation.Replace)
    blocks.fill(PLANKS_DARK_OAK, world(8, 5, 520), world(14, 5, 520), FillOperation.Replace)
})
```

```template
player.onChat("run", function () {
    blocks.fill(PLANKS_DARK_OAK, world(-8, 5, 520), world(-14, 5, 520), FillOperation.Replace)
    blocks.fill(PLANKS_DARK_OAK, world(-2, 5, 516), world(2, 5, 516), FillOperation.Replace)
    blocks.fill(PLANKS_DARK_OAK, world(8, 5, 520), world(10, 5, 520), FillOperation.Replace)
})
```
