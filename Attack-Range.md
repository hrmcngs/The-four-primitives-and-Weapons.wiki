# 攻撃範囲attribute

攻撃範囲は `the_four_primitives_and_weapons:entity_reach` attribute で設定できます。
初期値は3ブロックです。設定した値と初期値3の差分が、実際のリーチへ加算されます。

旧IDの `forge:entity_reach` が付いた既存アイテムも互換表示されますが、新しいアイテムにはMOD側のIDを使用してください。

## プレイヤーへ直接設定する

攻撃範囲の基礎値を5ブロックにする:

```mcfunction
/attribute @s the_four_primitives_and_weapons:entity_reach base set 5
```

現在値を確認する:

```mcfunction
/attribute @s the_four_primitives_and_weapons:entity_reach get
```

基礎値を初期値の3ブロックへ戻す:

```mcfunction
/attribute @s the_four_primitives_and_weapons:entity_reach base set 3
```

## MOBへ設定する

攻撃範囲はプレイヤー専用ではありません。すべてのMOBに設定でき、MOBの場合は近接攻撃が届く距離が変化します。

```mcfunction
/attribute @e[type=zombie,limit=1,sort=nearest] the_four_primitives_and_weapons:entity_reach base set 10
```

MOB側で変化するのは近接攻撃の判定距離だけです。ターゲットを見つける距離は `minecraft:generic.follow_range` で別に設定してください。

## アイテムへ設定する

`AttributeModifiers` に `the_four_primitives_and_weapons:entity_reach` を指定すると、装備中だけ攻撃範囲を変更できます。
次の例は、金の剣をメインハンドに持っている間、攻撃範囲を2ブロック加算します。

```mcfunction
/give @p minecraft:golden_sword{AttributeModifiers:[{AttributeName:"the_four_primitives_and_weapons:entity_reach",Amount:2.0d,Operation:0,UUID:[I;823412005,940381064,587177004,-731400890],Slot:"mainhand"}]}
```

`Amount` は最終的な距離ではなく加算値です。初期値3に `Amount:2.0d` を設定した場合、装備中の攻撃範囲は5ブロックになります。短くする場合は負数を指定できます。

`Name` は省略できます。`AttributeName` が設定されていれば、MODが内部名（`entity_reach`）を自動的に補完します。
`UUID` はバニラ側の読み込み処理で必須のため省略できません。

ツールチップでは、指定した `When in ...` の欄に、攻撃力・攻撃速度と同じ緑色の書式で「最終値 攻撃範囲」と表示されます。たとえば初期値3に `Amount:2.0d` を設定した場合の表示は `5 攻撃範囲` です。MOD内の武器だけでなく、バニラや他MODのアイテムにも設定できます。

## 装備部位

`Slot` には次の値を指定できます。

| Slot | 適用される部位 |
|---|---|
| `mainhand` | メインハンド |
| `offhand` | オフハンド |
| `head` | 頭 |
| `chest` | 胴 |
| `legs` | 脚 |
| `feet` | 足 |

オフハンドに持っている間だけ1ブロック加算する例:

```mcfunction
/give @p minecraft:golden_sword{AttributeModifiers:[{AttributeName:"the_four_primitives_and_weapons:entity_reach",Amount:1.0d,Operation:0,UUID:[I;193746281,1203948576,-835729104,629174305],Slot:"offhand"}]}
```

同じアイテムへ複数のattribute modifierを設定する場合は、それぞれ異なるUUIDを使用してください。

## Operation

通常は加算を表す `Operation:0` を使用してください。

| Operation | 計算方法 |
|---|---|
| `0` | 固定値を加算 |
| `1` | 基礎値に対する割合を加算 |
| `2` | 最終値を割合で乗算 |

## 上限

| 項目 | 値 |
|---|---|
| 初期値 | 3 |
| 最小値 | 0 |
| 最大値 | 100000 |
