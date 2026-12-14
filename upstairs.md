# 2階部分を作ろう！

### @explicitHints 1

### @hideDone true

## 3種類の魔法を見分けよう

緑の **▶** → **T** → **run** 。その場で上と下を見よう。**C** で戻り、柱6本、はり3本、床1枚の命令を探してね。

### ~ tutorialhint

「柱の上」を使う6つは柱。次の3つは高さ12のはり。いちばん下は高さ6の床だよ。

```blocks
player.onChat("run", function () {
    let 柱の上 = 10
    blocks.fill(PLANKS_DARK_OAK, world(7, 7, 1019), world(7, 柱の上, 1019), FillOperation.Replace)
    blocks.fill(PLANKS_DARK_OAK, world(15, 7, 1019), world(15, 柱の上, 1019), FillOperation.Replace)
    blocks.fill(PLANKS_DARK_OAK, world(16, 7, 1020), world(16, 柱の上, 1020), FillOperation.Replace)
    blocks.fill(PLANKS_DARK_OAK, world(16, 7, 1028), world(16, 柱の上, 1028), FillOperation.Replace)
    blocks.fill(PLANKS_DARK_OAK, world(7, 7, 1029), world(7, 柱の上, 1029), FillOperation.Replace)
    blocks.fill(PLANKS_DARK_OAK, world(15, 7, 1029), world(15, 柱の上, 1029), FillOperation.Replace)
    blocks.fill(PLANKS_DARK_OAK, world(8, 12, 1019), world(14, 12, 1019), FillOperation.Replace)
    blocks.fill(PLANKS_DARK_OAK, world(16, 12, 1021), world(16, 12, 1027), FillOperation.Replace)
    blocks.fill(PLANKS_DARK_OAK, world(8, 12, 1029), world(14, 12, 1029), FillOperation.Replace)
    blocks.fill(PLANKS_DARK_OAK, world(-14, 6, 1021), world(14, 6, 1021), FillOperation.Replace)
})
```

## 柱をはりまでのばそう

「柱の上」は6本で使う数字に名前をつけたもの。最初の **10** を、はりと同じ高さに変えよう。6本がいっぺんにのびるよ。

### ~ tutorialhint

はりの高さは12。柱は7から12までで6段になるね。

```blocks
player.onChat("run", function () {
    let 柱の上 = 12
    blocks.fill(PLANKS_DARK_OAK, world(7, 7, 1019), world(7, 柱の上, 1019), FillOperation.Replace)
    blocks.fill(PLANKS_DARK_OAK, world(15, 7, 1019), world(15, 柱の上, 1019), FillOperation.Replace)
    blocks.fill(PLANKS_DARK_OAK, world(16, 7, 1020), world(16, 柱の上, 1020), FillOperation.Replace)
    blocks.fill(PLANKS_DARK_OAK, world(16, 7, 1028), world(16, 柱の上, 1028), FillOperation.Replace)
    blocks.fill(PLANKS_DARK_OAK, world(7, 7, 1029), world(7, 柱の上, 1029), FillOperation.Replace)
    blocks.fill(PLANKS_DARK_OAK, world(15, 7, 1029), world(15, 柱の上, 1029), FillOperation.Replace)
    blocks.fill(PLANKS_DARK_OAK, world(8, 12, 1019), world(14, 12, 1019), FillOperation.Replace)
    blocks.fill(PLANKS_DARK_OAK, world(16, 12, 1021), world(16, 12, 1027), FillOperation.Replace)
    blocks.fill(PLANKS_DARK_OAK, world(8, 12, 1029), world(14, 12, 1029), FillOperation.Replace)
    blocks.fill(PLANKS_DARK_OAK, world(-14, 6, 1021), world(14, 6, 1021), FillOperation.Replace)
})
```

## 床の魔法を思い出そう

最後の命令で、床を **1021** から奥に **7列** 張ろう。終わりの右はしを直して 緑の **▶** → **T** → **run** 。

### ~ tutorialhint

1021 が1列目。6を足した 1027 が7列目だよ。高さ6はそのまま。

```blocks
player.onChat("run", function () {
    let 柱の上 = 12
    blocks.fill(PLANKS_DARK_OAK, world(7, 7, 1019), world(7, 柱の上, 1019), FillOperation.Replace)
    blocks.fill(PLANKS_DARK_OAK, world(15, 7, 1019), world(15, 柱の上, 1019), FillOperation.Replace)
    blocks.fill(PLANKS_DARK_OAK, world(16, 7, 1020), world(16, 柱の上, 1020), FillOperation.Replace)
    blocks.fill(PLANKS_DARK_OAK, world(16, 7, 1028), world(16, 柱の上, 1028), FillOperation.Replace)
    blocks.fill(PLANKS_DARK_OAK, world(7, 7, 1029), world(7, 柱の上, 1029), FillOperation.Replace)
    blocks.fill(PLANKS_DARK_OAK, world(15, 7, 1029), world(15, 柱の上, 1029), FillOperation.Replace)
    blocks.fill(PLANKS_DARK_OAK, world(8, 12, 1019), world(14, 12, 1019), FillOperation.Replace)
    blocks.fill(PLANKS_DARK_OAK, world(16, 12, 1021), world(16, 12, 1027), FillOperation.Replace)
    blocks.fill(PLANKS_DARK_OAK, world(8, 12, 1029), world(14, 12, 1029), FillOperation.Replace)
    blocks.fill(PLANKS_DARK_OAK, world(-14, 6, 1021), world(14, 6, 1027), FillOperation.Replace)
})
```

```template
player.onChat("run", function () {
    let 柱の上 = 10
    blocks.fill(PLANKS_DARK_OAK, world(7, 7, 1019), world(7, 柱の上, 1019), FillOperation.Replace)
    blocks.fill(PLANKS_DARK_OAK, world(15, 7, 1019), world(15, 柱の上, 1019), FillOperation.Replace)
    blocks.fill(PLANKS_DARK_OAK, world(16, 7, 1020), world(16, 柱の上, 1020), FillOperation.Replace)
    blocks.fill(PLANKS_DARK_OAK, world(16, 7, 1028), world(16, 柱の上, 1028), FillOperation.Replace)
    blocks.fill(PLANKS_DARK_OAK, world(7, 7, 1029), world(7, 柱の上, 1029), FillOperation.Replace)
    blocks.fill(PLANKS_DARK_OAK, world(15, 7, 1029), world(15, 柱の上, 1029), FillOperation.Replace)
    blocks.fill(PLANKS_DARK_OAK, world(8, 12, 1019), world(14, 12, 1019), FillOperation.Replace)
    blocks.fill(PLANKS_DARK_OAK, world(16, 12, 1021), world(16, 12, 1027), FillOperation.Replace)
    blocks.fill(PLANKS_DARK_OAK, world(8, 12, 1029), world(14, 12, 1029), FillOperation.Replace)
    blocks.fill(PLANKS_DARK_OAK, world(-14, 6, 1021), world(14, 6, 1021), FillOperation.Replace)
})
```
