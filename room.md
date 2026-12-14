# 部屋を作ろう！

### @explicitHints 1

### @hideDone true

## 中に入れるかな？

2つの命令はどちらも白い羊毛だよ。緑の **▶** → **T** → **run** 。中まで羊毛でいっぱいだね。**C** で戻ろう。

### ~ tutorialhint

1つ目は大きな箱。2つ目はその内側を同じ材料でうめているよ。中をからっぽにするには何を入れる？

```blocks
player.onChat("run", function () {
    blocks.fill(WOOL, world(7, 7, 1770), world(15, 11, 1778), FillOperation.Replace)
    blocks.fill(WOOL, world(8, 7, 1771), world(14, 11, 1776), FillOperation.Replace)
})
```

## 見えない材料を使おう

2つ目の材料だけを **空気** に変えよう。上から見たとき、どのかべも厚さ1になるかな？ 奥の数字を見くらべよう。

### ~ tutorialhint

外側は 1770 から 1778 まで。内側は 1771 から 1776 まで。最後にまだ2列残っているね。

```blocks
player.onChat("run", function () {
    blocks.fill(WOOL, world(7, 7, 1770), world(15, 11, 1778), FillOperation.Replace)
    blocks.fill(AIR, world(8, 7, 1771), world(14, 11, 1776), FillOperation.Replace)
})
```

## かべを1列残そう

2つ目の終わりの **1776** をいくつにすれば、奥のかべが1列だけ残る？ 直して 緑の **▶** → **T** → **run** 。

### ~ tutorialhint

1778 まで空気にするとかべが消えるよ。手前で止めて 1777 にしよう。羊毛を置いてから空気でくりぬく順番も大切だね。

```blocks
player.onChat("run", function () {
    blocks.fill(WOOL, world(7, 7, 1770), world(15, 11, 1778), FillOperation.Replace)
    blocks.fill(AIR, world(8, 7, 1771), world(14, 11, 1777), FillOperation.Replace)
})
```

```template
player.onChat("run", function () {
    blocks.fill(WOOL, world(7, 7, 1770), world(15, 11, 1778), FillOperation.Replace)
    blocks.fill(WOOL, world(8, 7, 1771), world(14, 11, 1776), FillOperation.Replace)
})
```
