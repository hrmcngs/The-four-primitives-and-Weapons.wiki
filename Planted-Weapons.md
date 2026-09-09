# 戦地設営の杭・刀の設置と回収

「戦地設営の杭」 (`the_four_primitives_and_weapons:battle_stake`) を使うと、武器を地面に刺して配置できます。
このページの再設置・回収時消滅・衝突判定の仕様は、2026年9月9日の対応後のビルドが対象です。

## 刀を刺す

1. メインハンドに刺したい刀・剣などの武器を持ちます。
2. オフハンドに戦地設営の杭を持ちます。
3. ブロックの上面を右クリックします。

サバイバルでは武器を1本消費して設置します。杭は消費しません。クリエイティブでは武器も消費しません。

杭をメインハンドに持って空中を右クリックすると、「直立」「やや傾け」「深く刺す」「高く掲げる」「横倒し」のプリセットを切り替えられます。
設置後の位置・角度・大きさは [ラック・刺した武器の微調整](Weapon-Edit) を参照してください。

## 自分で設置した刀の回収・再設置

刺さっている刀にカーソルを合わせて右クリックすると回収できます。通常の設置刀は攻撃でも回収できます。忍者刀の紐・鎖による設置や次元移動の演出刀には専用の回収処理があります。

回収した武器はインベントリへ戻ります。入りきらない場合はドロップします。色・属性・耐久などのアイテム情報は保持されます。
**回収後は同じ場所にも再び刺せます。** 剣の原由来のアイテムを一律に再設置不可にする制限も撤廃されています。

## 剣の原に自然生成される刀

剣の原 (`the_four_primitives_and_weapons:blade_field`) に自然生成される刀には、エンティティNBTの **`DisappearOnPickup:1b`** が設定されます。

この刀は回収操作をすると、その場から消えます。**武器アイテムは手に入らず、ドロップもしません。** 時間経過で消える設定ではありません。

自分で杭を使って設置した刀は、指定がなければ通常どおり回収できます。剣の原で自分が設置した場合も同じです。アイテムに `DisappearOnPickup:1b` を付けて設置すると、自分で置いた刀も回収時に消えます。

## 当たり判定

設置した刀には、移動を妨げたり足場になったりする物理的な衝突判定はありません。プレイヤーなどは通り抜けられます。
回収・編集のためにカーソルを合わせるクリック判定は残っています。

## giveで回収すると消える刀を出す

Minecraft 1.20.1用のコマンドです。実行にはコマンド権限が必要です。

```mcfunction
# 回収時に消える鉄の刀
/give @p the_four_primitives_and_weapons:iron_katana{DisappearOnPickup:1b} 1

# 設置に使う戦地設営の杭
/give @p the_four_primitives_and_weapons:battle_stake 1

# 通常どおり回収できる鉄の刀
/give @p the_four_primitives_and_weapons:iron_katana{DisappearOnPickup:0b} 1
```

刀をメインハンド、杭をオフハンドに持ち、ブロック上面を右クリックして設置します。
アイテムの `DisappearOnPickup` が、設置した武器エンティティに引き継がれます。手持ちのまま勝手に消える設定ではありません。
`iron_katana` を他の設置対応武器IDへ変更しても同じ設定を使えます。

## 設置後の編集コマンド

対象から6ブロック以内で刀やラックにカーソルを合わせ、次のいずれかを実行します。編集画面を開くコマンドにOP権限は不要です。

```mcfunction
/weaponedit
/stabedit
/rackedit
```

3つとも同じ編集入口です。回収時に消える刀も、その場で回収せず編集画面を開けます。
刀の向き・傾き・高さ・ロール・大きさなどの操作は [ラック・刺した武器の微調整](Weapon-Edit) を参照してください。

## 回収時消滅をNBTで変更する

設置後の動作を決めるのは、**刺さった武器エンティティ** (`the_four_primitives_and_weapons:stabbed_weapon`) の `DisappearOnPickup` です。`/give` でアイテムにも同名NBTを指定でき、杭による設置時に値がコピーされます。

| 値 | 回収したときの動作 |
|---|---|
| `0b` | 武器を返してから設置エンティティを削除（通常の設置刀） |
| `1b` | 設置エンティティだけ削除し、武器は返さない（自然生成刀） |

コマンド実行権限がある場合、6ブロック以内の最も近い設置刀を変更できます。

```mcfunction
# 回収時に消える装飾にする
/data merge entity @e[type=the_four_primitives_and_weapons:stabbed_weapon,distance=..6,sort=nearest,limit=1] {DisappearOnPickup:1b}

# 通常どおり武器を回収できるようにする
/data merge entity @e[type=the_four_primitives_and_weapons:stabbed_weapon,distance=..6,sort=nearest,limit=1] {DisappearOnPickup:0b}

# 現在の設定を確認
/data get entity @e[type=the_four_primitives_and_weapons:stabbed_weapon,distance=..6,sort=nearest,limit=1] DisappearOnPickup
```

設定はワールドの保存・再読み込み後も維持されます。
旧データでこのNBTがない場合、中の武器に `BladeFieldNaturalWeapon:1b` が付いた自然生成刀は、読み込み時に回収時消滅へ移行します。`DisappearOnPickup:0b` を明示した場合は、その指定が優先されます。

`/data merge entity` は現在の設置エンティティだけを変更します。回収できる設定に戻して取り出しても、元アイテムに `DisappearOnPickup:1b` が残っている場合は次回設置時に再び有効になります。
