# 床を張ろう！

### @explicitHints 1

### @hideDone true

## どんな形が出るかな？

始まりと終わりを見くらべよう。ちがうのは左の数字だけ。できるのは **① 横一列の板　② 高い柱　③ 広い床** のどれかな？ ひとつ選んでから次へ。

### ~ tutorialhint

左の数字は横の場所。高さと奥の場所が同じなら、どちらにのびるかな？

```blocks
player.onChat("run", function () {
    blocks.fill(PLANKS_DARK_OAK, world(-14, 1, 271), world(14, 1, 271), FillOperation.Replace)
})
```

## 予想をためそう

まだ数字は変えないよ。緑の **▶** → **T** → **run** 。どんな形になった？ **C** で戻って答え合わせをしよう。

### ~ tutorialhint

答えは①。奥の場所がどちらも 271 なので、板は横一列に並ぶよ。

```blocks
player.onChat("run", function () {
    blocks.fill(PLANKS_DARK_OAK, world(-14, 1, 271), world(14, 1, 271), FillOperation.Replace)
})
```

## 1列を7列に広げよう

奥にも板を並べて、床を作ろう。最初の **271** も1列目に数えるよ。7列目はいくつかな？ 「範囲の終わり」の **右はし** だけを変えよう。

### ~ tutorialhint

271、272、273…と指を折って数えよう。7列目は 271 に 6 を足したところだよ。

```blocks
player.onChat("run", function () {
    blocks.fill(PLANKS_DARK_OAK, world(-14, 1, 271), world(14, 1, 271), FillOperation.Replace)
})
```

## 床の魔法をかけよう

緑の **▶** → **T** → **run** 。板が奥まで広がったら成功！ 「7列なのに、なぜ6を足したの？」と聞かれたら、どう答える？

### ~ tutorialhint

始まりの列も床に入るよ。271、272、273、274、275、276、277 で7列だね。

```blocks
player.onChat("run", function () {
    blocks.fill(PLANKS_DARK_OAK, world(-14, 1, 271), world(14, 1, 277), FillOperation.Replace)
})
```

```template
player.onChat("run", function () {
    blocks.fill(PLANKS_DARK_OAK, world(-14, 1, 271), world(14, 1, 271), FillOperation.Replace)
})
```
