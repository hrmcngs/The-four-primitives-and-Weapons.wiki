# 回避率attribute

回避率は `the_four_primitives_and_weapons:evasion` attribute で設定できます。
初期値は0（回避しない）で、単位は%です。値が100で敵の攻撃を必ず回避します。

回避が成功すると、その攻撃はダメージ・ノックバック・無敵時間ごと消滅します。演出（パーティクル・効果音・メッセージ）は出ません。

100を超えた分は「反射」に使われます。詳しくは[反射](#反射)を参照してください。

## 回避の対象になる攻撃

| 攻撃 | 回避 |
|---|---|
| MOB・プレイヤーの近接攻撃 | ○ |
| 矢・弾・投擲物などの飛び道具 | ○ |
| 攻撃者がいる爆発・魔法ダメージ | ○ |
| 落下・窒息・飢餓・炎上などの環境ダメージ | ✕ |
| 奈落 / `/kill` などの無敵貫通ダメージ | ✕ |
| 自分自身が原因のダメージ（自分の爆発・自分の矢） | ✕ |

判定はサーバー側でのみ行われます。

## プレイヤーへ直接設定する

回避率を25%にする:

```mcfunction
/attribute @s the_four_primitives_and_weapons:evasion base set 25
```

現在値を確認する:

```mcfunction
/attribute @s the_four_primitives_and_weapons:evasion get
```

初期値の0へ戻す:

```mcfunction
/attribute @s the_four_primitives_and_weapons:evasion base set 0
```

## MOBへ設定する

回避率はプレイヤー専用ではありません。すべてのMOBに設定できます。

```mcfunction
/attribute @e[type=zombie,limit=1,sort=nearest] the_four_primitives_and_weapons:evasion base set 50
```

## 防具・アイテムへ設定する

`AttributeModifiers` に `the_four_primitives_and_weapons:evasion` を指定すると、装備中だけ回避率を変更できます。
次の例は、鉄のチェストプレートを着ている間、回避率を15%加算します。

```mcfunction
/give @p minecraft:iron_chestplate{AttributeModifiers:[{AttributeName:"the_four_primitives_and_weapons:evasion",Amount:15.0d,Operation:0,UUID:[I;1554382001,733910284,1290477355,-482103977],Slot:"chest"}]}
```

`Name` は省略できます。`AttributeName` が設定されていれば、MODが内部名（`evasion`）を自動的に補完します。
`UUID` はバニラ側の読み込み処理で必須のため省略できません。同じアイテムへ複数のattribute modifierを設定する場合は、それぞれ異なるUUIDを使用してください。

> **注意**: バニラの仕様として、`AttributeModifiers` を書いたアイテムは本来持っていたmodifier（防具値・靭性など）が上書きされて消えます。防具値を残す場合は `minecraft:generic.armor` などを同じ配列に併記してください。

装備部位 `Slot` と `Operation` の指定方法は[攻撃範囲attribute](Attack-Range)と同じです。

## 反射

回避率が100を超えていると、回避した攻撃を攻撃者へ跳ね返します。跳ね返すダメージ量は100刻みの段階式で、100ごとに敵ダメージの5%ずつ増えます。

| 回避率 | 回避 | 反射ダメージ |
|---|---|---|
| 0〜99 | その%で回避 | なし |
| 100 | 必ず回避 | なし |
| 101〜200 | 必ず回避 | 敵ダメージの5% |
| 201〜300 | 必ず回避 | 10% |
| 301〜400 | 必ず回避 | 15% |
| 1001〜1100 | 必ず回避 | 50% |
| 2001〜2100 | 必ず回避 | 100%（等倍） |

反射は回避に成功した攻撃だけに発生します。倍率に上限はないので、値を上げれば等倍を超える反射もできます。

必ず回避して等倍で跳ね返す設定:

```mcfunction
/attribute @s the_four_primitives_and_weapons:evasion base set 2001
```

反射ダメージの基準値は防具計算前の元ダメージで、`thorns`（棘の鎧と同じ扱い）として攻撃者へ与えられます。
反射先は攻撃者本人（矢の場合は射手）です。射手が不明な場合は直接当たったエンティティへ返します。
反射で与えたダメージがさらに反射されることはありません（相手の回避判定は通常どおり働きます）。

## 上限

| 項目 | 値 |
|---|---|
| 初期値 | 0 |
| 最小値 | 0 |
| 最大値 | 100000 |
