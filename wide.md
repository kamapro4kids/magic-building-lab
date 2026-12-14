# 階段の幅を広くしよう！

### @explicitHints 1

### @hideDone true

## 上から見たら何列？

始まりも終わりも、左の数字が **0** だね。横に何列できるかな？ くり返しの回数は変えないよ。

### ~ tutorialhint

0 から 0 まではまん中の1列だけ。横に広げるには両はしの場所を変えるよ。

```blocks
player.onChat("run", function () {
    for (let 段 = 0; 段 <= 4; 段++) {
        blocks.fill(PLANKS_DARK_OAK, world(0, 段 + 2, 段 + 1526), world(0, 段 + 2, 段 + 1526), FillOperation.Replace)
    }
})
```

## 片側を広げよう

始まりの左の数字を **−1** にして 緑の **▶** → **T** → **run** 。2列になったかな？ **C** で戻ろう。

### ~ tutorialhint

−1 と 0 で2列。高さと奥の計算はそのままだよ。

```blocks
player.onChat("run", function () {
    for (let 段 = 0; 段 <= 4; 段++) {
        blocks.fill(PLANKS_DARK_OAK, world(-1, 段 + 2, 段 + 1526), world(0, 段 + 2, 段 + 1526), FillOperation.Replace)
    }
})
```

## 反対側にも1列

終わりの左の数字を変えて、0 を中心に **3列** にしよう。緑の **▶** → **T** → **run** 。全部で何個の板を使ったかな？

### ~ tutorialhint

−1、0、1 の3列。5段あるので、板は3×5で15個だよ。

```blocks
player.onChat("run", function () {
    for (let 段 = 0; 段 <= 4; 段++) {
        blocks.fill(PLANKS_DARK_OAK, world(-1, 段 + 2, 段 + 1526), world(1, 段 + 2, 段 + 1526), FillOperation.Replace)
    }
})
```

```template
player.onChat("run", function () {
    for (let 段 = 0; 段 <= 4; 段++) {
        blocks.fill(PLANKS_DARK_OAK, world(0, 段 + 2, 段 + 1526), world(0, 段 + 2, 段 + 1526), FillOperation.Replace)
    }
})
```
