# 階段を作ろう！

### @explicitHints 1

### @hideDone true

## 0から1までで何段？

「段」は、くり返すたびに1ずつ増える数字だよ。0、1の順で動かすと階段は何段できる？ 予想して 緑の **▶** → **T** → **run** 。

### ~ tutorialhint

0のときは高さ2、1のときは高さ3。高さと奥の場所がいっしょに増えるから、階段になるよ。

```blocks
player.onChat("run", function () {
    for (let 段 = 0; 段 <= 1; 段++) {
        blocks.fill(PLANKS_DARK_OAK, world(0, 段 + 2, 段 + 1275), world(0, 段 + 2, 段 + 1275), FillOperation.Replace)
    }
})
```

## もう1段ためそう

**C** で戻って、くり返しの最後を 1 から **2** に変えよう。緑の **▶** → **T** → **run** 。何段になった？

### ~ tutorialhint

0、1、2 の3回。段が2のとき、高さは 2＋2 で4だね。

```blocks
player.onChat("run", function () {
    for (let 段 = 0; 段 <= 2; 段++) {
        blocks.fill(PLANKS_DARK_OAK, world(0, 段 + 2, 段 + 1275), world(0, 段 + 2, 段 + 1275), FillOperation.Replace)
    }
})
```

## 2階までとどけよう

全部で **5段** にしたいよ。**C** で最後の数字だけ変えて 緑の **▶** → **T** → **run** 。0から数えるのを忘れずに！

### ~ tutorialhint

0、1、2、3、4 で5回。最後の高さは 4＋2 で6になるよ。

```blocks
player.onChat("run", function () {
    for (let 段 = 0; 段 <= 4; 段++) {
        blocks.fill(PLANKS_DARK_OAK, world(0, 段 + 2, 段 + 1275), world(0, 段 + 2, 段 + 1275), FillOperation.Replace)
    }
})
```

```template
player.onChat("run", function () {
    for (let 段 = 0; 段 <= 1; 段++) {
        blocks.fill(PLANKS_DARK_OAK, world(0, 段 + 2, 段 + 1275), world(0, 段 + 2, 段 + 1275), FillOperation.Replace)
    }
})
```
