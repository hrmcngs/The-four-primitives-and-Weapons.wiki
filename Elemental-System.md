# 属性一覧と属性コマンド

属性はアイテムNBTの `ElementType` と `ElementLevel` で管理されます。
炎+魂の燐火合成だけは、内部NBTに `ElementType2` / `ElementLevel2` を追加して2属性を保持できます。
`ElementType` は大文字小文字どちらでも読めます。魔導書系アイテムは手持ち、オフハンド、またはCuriosの `book` スロットに装備すると攻撃や属性防御に使われます。

## 属性一覧

| 属性 | ElementType / コマンド名 | 対応アイテム/魔導書 | カウンター |
|---|---|---|---|
| 火 | `FIRE` / `fire` | `FireballItem` | 水 |
| 氷 | `ICE` / `ice` | `IceBookItem` | 火 |
| 水 | `WATER` / `water` | `BubbleshotItem` | 雷 |
| 風 | `WIND` / `wind` | `WindStepItem`, `StormItem` | 氷 |
| 雷 | `THUNDER` / `thunder` | `ThunderboltItem` | 風 |
| 電気 | `ELECTRIC` / `electric` | `ElectricBookItem` | 風 |
| 侵食 | `CORROSION` / `corrosion` | `CorrosionBookItem` | 水 |
| 聖 | `HOLY` / `holy` | `HolyBookItem` | 闇 |
| 闇 | `DARK` / `dark` | `DarknessItem` | 聖 |
| 瘴気 | `MIASMA` / `miasma` | `MiasmaBookItem` | 聖 |
| 血 | `BLOOD` / `blood` | Rivers of Blood系 / NBT付与 | 聖 |
| 消滅 | `ERASURE` / `erasure` | `ErasureBookItem` | なし |
| 魂 | `SOUL` / `soul` | `SoulBookItem` / NBT付与 | 聖 |
| 燐火 | `SOUL_FIRE` / `soul_fire` | 炎+魂 1:1 合成 / `SoulFireBookItem` | 水 |

カウンター属性の魔導書を `book` スロットなどに装備していると、対応する属性ダメージを無効化できます。
`StormItem` は風+水+雷の複合本として扱われ、電気、雷、火、侵食、水へのカウンターになります。

## 属性効果

| 属性 | 主な効果 |
|---|---|
| 火 | 炎上と短いDoT。レベルで炎上時間が伸びます。 |
| 氷 | ダメージ倍率、移動速度低下、凍結系効果。 |
| 水 | 移動速度低下。 |
| 風 | 攻撃強化、Strength付与。 |
| 雷 | 水濡れ相手へのボーナス、鉄/金装備への導電ボーナス、水中AoE。 |
| 電気 | 水濡れ相手へのボーナス、連鎖ダメージ、鉄/チェーン装備への導電ボーナス。 |
| 侵食 | 防御力低下、Weakness、レベル2以上でDoT。 |
| 聖 | アンデッド特効、発光、アンデッド炎上、高レベルで浄化頻度上昇。 |
| 闇 | 暗所ボーナス、Blindness、レベル3以上でDoT、既存デバフ延長。 |
| 瘴気 | 回復阻害、DoT、高レベルで回復完全阻害。 |
| 血 | 血属性DoT系の特殊効果。 |
| 消滅 | 通常攻撃は普通に通し、防御側では遠距離攻撃、属性攻撃、属性武器/魔導書を持つ相手の攻撃を無効化します。 |
| 魂 | 対象の残り体力が低いほど追加ダメージ。 |
| 燐火 | 炎+魂が同じレベルで1:1の時の表示/実効属性。対象の残り体力が低いほど追加ダメージを与え、青白い魂の炎で燃やします。 |

属性武器を直持ちするか、封なし鞘に入れて持ち歩くと、属性ごとの持ち歩きデバフが発生します。
封付き鞘 (`Feyn:"sigiled"`) は中の武器の属性/呪を遮断します。
詳しくは [封と呪（Feyn NBT）](Feyn-Seal) と [属性持ち歩きデバフと適性attribute](Elemental-Aptitude) を見てください。

## NBTで属性を付ける

```mcfunction
/give @p minecraft:diamond_sword{ElementType:"HOLY",ElementLevel:10}
/give @p the_four_primitives_and_weapons:old_katana{ElementType:"ICE",ElementLevel:5}
/give @p the_four_primitives_and_weapons:old_katana{ElementType:"erasure",ElementLevel:1}
/give @p the_four_primitives_and_weapons:old_katana{ElementType:"fire",ElementLevel:5,ElementType2:"soul",ElementLevel2:5}
```

`ElementLevel` は基本的に1以上です。テストコマンド側では1から100までを受け付けます。

炎と魂が `ElementLevel` / `ElementLevel2` で同じ値になっている時だけ、表示名と実効処理が燐火になります。
内部NBTは `SOUL_FIRE` に置き換わらず、炎と魂の2属性のまま残ります。レベルが違う場合は燐火にはならず、通常の属性として扱われます。

## 属性合成

レアリティ強化台で中央アイテムと触媒枠の片方が同レベルの `FIRE` + `SOUL` になると、出力は燐火として表示されます。
この時もNBTは `ElementType:"fire"` と `ElementType2:"soul"` のように2属性を保持し、`ElementType:"soul_fire"` にはしません。
アドオン魔導書やNBTで属性が付いたアドオン武器でも、炎と魂が1:1なら同じ判定になります。

## 適性attributeをコマンドで設定する

属性の持ち歩きデバフは、対応する適性attributeで軽減または無効化できます。
適性値が属性Lv以上なら、その属性デバフは発生しません。

```mcfunction
/attribute @s the_four_primitives_and_weapons:fire_aptitude base set 5
/attribute @s the_four_primitives_and_weapons:erasure_aptitude base set 3
/attribute @s the_four_primitives_and_weapons:curse_aptitude base set 1
```

属性ごとのattribute IDは [属性持ち歩きデバフと適性attribute](Elemental-Aptitude) にまとめています。

## テストコマンド

テスト系コマンドは権限レベル2以上で使えます。

| コマンド | 内容 |
|---|---|
| `/test element <属性> [レベル]` | 手に持っている武器へ属性を付与します。 |
| `/test elementall [レベル] [アイテム]` | 全属性の武器をまとめて入手します。アイテム省略時は `minecraft:diamond_sword` です。 |
| `/test damage <ダメージ量> <属性> [レベル]` | 最寄りのMobへ属性ダメージを与えます。 |
| `/test damageall <ダメージ量> [レベル]` | デバッグMobへ全属性ダメージを順番に与えます。 |
| `/test dps <属性> <レベル> <秒数>` | 指定属性のDPSテストを行います。 |
| `/damage <対象> <ダメージ量> <属性> [レベル]` | 指定した対象へ属性ダメージを与えます。 |

例:

```mcfunction
/test element holy 10
/test element ice 5
/test elementall 5 the_four_primitives_and_weapons:iron_katana
/test damage 20 electric 3
/test damageall 10 5
/test dps fire 5 10
/damage @e[type=zombie,limit=1] 20 holy 5
/damage @p 10 ice 3
```

コマンドで使う属性名:

```text
fire, ice, water, wind, thunder, electric, corrosion, holy, dark, miasma, blood, erasure, soul, soul_fire
```

`/test element`、`/test elementall`、`/test damage`、`/test damageall` の補完候補は攻撃用属性中心なので、`erasure` は補完に出ません。
消滅属性の挙動確認は、NBTで `ElementType:"erasure"` を付けた武器や `ErasureBookItem` を使うのが分かりやすいです。

## 便利な補助コマンド

| コマンド | 内容 |
|---|---|
| `/test debugmob` | テスト用Mobを出します。 |
| `/test heal` | 自分を回復します。 |
| `/test god` | 無敵テスト用の切り替えをします。 |
| `/test info` | 現在のテスト情報を表示します。 |
| `/test clear [半径]` | 周囲のテストMobを消します。 |
| `/test cleanblocks [半径]` | テストで置かれたブロックを掃除します。 |
# シェーダー使用時の属性粒子

VanillaLite 2.0.16-test: 色付きグレースケール粒子（dustなど）を、独自の材質照明ではなくバニラのライトマップと粒子色で描く方式へ変更しました。輪郭はピクセル単位で取得し、透明度の破棄基準もバニラに合わせています。白いEND_RODは従来の描画経路に戻しています。Minecraft 1.20.1の粒子シェーダーとの処理照合、ZIP整合性確認済み。ゲーム内の表示・シェーダー実行確認は未実施で、黒い立体状のdustが改善したかは未確認です。以下は過去の調整履歴です。

LunaのEND_ROD（星形の発光粒子）はdustとは別の演出です。一度行った通常技からのEND_ROD削除は取り消し、斬撃・回転斬り・振り下ろしの演出を復元しました。dustの表示問題は未解決で、以下のシェーダー調整だけでは改善を確認できていません。

VanillaLite 2.0.15-testでは、2.0.14の対象外だった白い粒子も補正します。グレースケール画像を使う粒子について、色による発光判定と鏡面反射を抑制し、面の向きによる陰影を外し、照明による明るさの増幅を元の粒子色までに制限します。武器以外の同形式の粒子にも適用されます。Lunaの追加粒子の数や形は変更していません。ZIP整合性は確認済みで、ゲーム内の表示確認は未実施です。

VanillaLite 2.0.14-testでは、dust系粒子に残っていた太陽・月の鏡面ハイライトも無効にしました。通常技で粒が「キラッ」と光る現象への対策です。粒の色と拡散照明は維持します。実際のゲーム画面での確認は未実施です。

VanillaLite 2.0.13-testでは、武器・スキルの色付きdust系粒子を発光・溶岩・水として補正する色判定から除外し、元の色と通常の照明で描画します。同じ「グレースケールの画像に色を付ける」方式のバニラ粒子にも適用されます。更新したシェーダーを選択して再読み込みしてください。ZIPの生成・整合性は確認済みですが、ゲーム内の見た目は未確認です。
