# 屋根を作ろう！

### @explicitHints 1

### @hideDone true

## 屋根はどこまでのびる？

始まりは **−15**、終わりは **0** 。屋根は反対のはしまでとどくかな？ 緑の **▶** → **T** → **run** で確かめよう。

### ~ tutorialhint

0 は屋根のまん中。今は2段だけ、半分ほど板が並んでいるよ。

```blocks
player.onChat("run", function () {
    for (let 段 = 0; 段 <= 1; 段++) {
        blocks.fill(PLANKS_ACACIA, world(-15, 段 + 13, 段 + 2269), world(0, 段 + 13, 段 + 2269), FillOperation.Replace)
    }
})
```

## はりの魔法を思い出そう

**C** で、まん中から反対側にも同じ長さだけのばそう。終わりの左の数字を直して 緑の **▶** → **T** → **run** 。

### ~ tutorialhint

−15 の反対は 15。−15 から 15 まで、まん中の 0 も入れると31個の板だよ。

```blocks
player.onChat("run", function () {
    for (let 段 = 0; 段 <= 1; 段++) {
        blocks.fill(PLANKS_ACACIA, world(-15, 段 + 13, 段 + 2269), world(15, 段 + 13, 段 + 2269), FillOperation.Replace)
    }
})
```

## 最後のすきまをふさごう

**C** で、くり返しを全部で **5回** にしよう。緑の **▶** → **T** → **run** 。完成したら、先生にいちばん気に入った魔法を教えてね！

### ~ tutorialhint

0 から 4 までで5回。横に31個ずつ、5段で155個の板を並べられるよ。

```blocks
player.onChat("run", function () {
    for (let 段 = 0; 段 <= 4; 段++) {
        blocks.fill(PLANKS_ACACIA, world(-15, 段 + 13, 段 + 2269), world(15, 段 + 13, 段 + 2269), FillOperation.Replace)
    }
})
```

```template
player.onChat("run", function () {
    for (let 段 = 0; 段 <= 1; 段++) {
        blocks.fill(PLANKS_ACACIA, world(-15, 段 + 13, 段 + 2269), world(0, 段 + 13, 段 + 2269), FillOperation.Replace)
    }
})
```
