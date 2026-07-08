# 封と呪（Feyn NBT）

封と呪は `Feyn` という文字列NBTで管理されます。
属性の `ElementType` / `ElementLevel` とは別のNBTですが、持ち歩きデバフでは属性と一緒に判定されます。

| 表示 | NBT | 主な対象 | 効果 |
|---|---|---|---|
| 封 | `Feyn:"sigiled"` | 鞘 | 鞘の中の武器が持つ属性/呪の持ち歩きデバフを遮断します。 |
| 呪 | `Feyn:"cursed"` | 武器、Mobなど | 持ち歩き時は呪デバフ対象になります。攻撃対象に付いた場合は呪武器の追加効果の判定にも使われます。 |

## 封付き鞘

封付き鞘は、中に入っている武器の `ElementType`、`ElementLevel`、`ElementType2`、`ElementLevel2`、`Feyn:"cursed"` を持ち歩きデバフとして外へ漏らさない鞘です。

つまり、属性武器や呪武器を普通の鞘に入れて持ち歩くとデバフを受けますが、`Feyn:"sigiled"` が付いた鞘に入れている場合はその中身のデバフを受けません。

封は中の武器から属性や呪を消すものではありません。抜刀したり、封付きではない鞘へ移したり、直接持ったりすれば、その武器の属性/呪はまた通常通り判定されます。

## 作り方

封付き鞘はクラフトで作れます。

| レシピ | 結果 |
|---|---|
| `saya` + `purple_dye` + `string` | `the_four_primitives_and_weapons:saya{Feyn:"sigiled"}` |
| `saya` + `ofuda` + `string` | `the_four_primitives_and_weapons:saya{Feyn:"sigiled"}` |

`ofuda` は封印の力を持つ護符です。

## コマンド例

封付き鞘を直接出す:

```mcfunction
/give @p the_four_primitives_and_weapons:saya{Feyn:"sigiled"}
```

呪武器を直接出す:

```mcfunction
/give @p the_four_primitives_and_weapons:old_katana{Feyn:"cursed"}
```

属性と呪を同時に付ける:

```mcfunction
/give @p the_four_primitives_and_weapons:old_katana{Feyn:"cursed",ElementType:"FIRE",ElementLevel:5}
```

## 持ち歩きデバフとの関係

持ち歩きデバフの判定は次のようになります。

| 状態 | 判定 |
|---|---|
| 属性/呪武器を手に持つ | デバフ対象 |
| 属性/呪武器を封なし鞘に入れる | デバフ対象 |
| 属性/呪武器を封付き鞘に入れる | デバフ遮断 |
| `curse_aptitude >= 1` | 呪デバフを無効化 |
| 属性適性が属性Lv以上 | その属性の持ち歩きデバフを無効化 |

属性適性については [属性持ち歩きデバフと適性attribute](Elemental-Aptitude) を見てください。
炎+魂 1:1 の燐火NBTも、中身が封付き鞘に入っている間は燐火デバフとして漏れません。

## アドオンで使う場合

アドオン側でも、鞘アイテムに `Feyn:"sigiled"` が付いていれば封付き鞘として扱えます。
外部アドオンの鞘・武器でも、通常の納刀データと同じ仕組みで中身を保持している場合は、封付き鞘の中身は持ち歩きデバフ判定から除外されます。

見た目用モデルは任意です。モデルを変えたい場合は、封付き鞘用のitem modelやsaya modelを追加してください。
