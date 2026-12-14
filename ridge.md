# 棟を作ろう！

### @explicitHints 1

### @hideDone true

## 石は近づく？ はなれる？

「段」が1増えると、**2019 に足す** 石と **2029 から引く** 石はどう動く？ 予想して 緑の **▶** → **T** → **run** 。

### ~ tutorialhint

0のときは 2019 と 2029。1のときは 2020 と 2028。両方とも上に1段進みながら近づくよ。

```blocks
player.onChat("run", function () {
    for (let 段 = 0; 段 <= 2; 段++) {
        blocks.place(STONE, world(-16, 段 + 13, 段 + 2019))
        blocks.place(STONE, world(-16, 段 + 13, 2029 - 段))
        blocks.place(STONE, world(16, 段 + 13, 段 + 2019))
        blocks.place(STONE, world(16, 段 + 13, 2029 - 段))
    }
})
```

## 出会う直前を見よう

**C** でくり返しの最後を **4** に変えて 緑の **▶** → **T** → **run** 。上の石と石の間はあと何マス？

### ~ tutorialhint

2019＋4 は 2023、2029−4 は 2025。間に 2024 があるね。

```blocks
player.onChat("run", function () {
    for (let 段 = 0; 段 <= 4; 段++) {
        blocks.place(STONE, world(-16, 段 + 13, 段 + 2019))
        blocks.place(STONE, world(-16, 段 + 13, 2029 - 段))
        blocks.place(STONE, world(16, 段 + 13, 段 + 2019))
        blocks.place(STONE, world(16, 段 + 13, 2029 - 段))
    }
})
```

## てっぺんで出会わせよう

**C** で、2つの計算の答えが同じになる段までくり返そう。緑の **▶** → **T** → **run** 。最後の段は、石が重なると何個に見えるかな？

### ~ tutorialhint

2019＋5 も 2029−5 も 2024。片側のてっぺんでは同じ場所に2回置くから、石は1個に見えるよ。

```blocks
player.onChat("run", function () {
    for (let 段 = 0; 段 <= 5; 段++) {
        blocks.place(STONE, world(-16, 段 + 13, 段 + 2019))
        blocks.place(STONE, world(-16, 段 + 13, 2029 - 段))
        blocks.place(STONE, world(16, 段 + 13, 段 + 2019))
        blocks.place(STONE, world(16, 段 + 13, 2029 - 段))
    }
})
```

```template
player.onChat("run", function () {
    for (let 段 = 0; 段 <= 2; 段++) {
        blocks.place(STONE, world(-16, 段 + 13, 段 + 2019))
        blocks.place(STONE, world(-16, 段 + 13, 2029 - 段))
        blocks.place(STONE, world(16, 段 + 13, 段 + 2019))
        blocks.place(STONE, world(16, 段 + 13, 2029 - 段))
    }
})
```
