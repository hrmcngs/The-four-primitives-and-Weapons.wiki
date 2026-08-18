# レアリティシステム

## ツールチップ枠

すべてのアイテムのツールチップにレアリティ枠が表示されます。

| レアリティ | 枠 |
|---|---|
| `COMMON` | 淡い水色のブラケット枠 |
| `UNCOMMON` | 緑色の回路状コーナー枠 |
| `RARE` | 青色の回路状コーナー枠 |
| `EPIC` | 紫色の回路状コーナー枠 |
| `LEGENDARY` | 金色の二重迷路枠 |
| `FORBIDDEN` | 赤黒い茨枠 |

独自レアリティが付いていないアイテムには、バニラの
`COMMON` / `UNCOMMON` / `RARE` / `EPIC` が使用されます。
独自の `WeaponRarity` NBT がある場合は、バニラのレアリティより優先されます。

## `/give` でレアリティを指定する

Minecraft 1.20.1では、アイテムNBTへ `WeaponRarity` を指定します。

```mcfunction
/give @s minecraft:diamond_sword{WeaponRarity:"COMMON"}
/give @s minecraft:diamond_sword{WeaponRarity:"UNCOMMON"}
/give @s minecraft:diamond_sword{WeaponRarity:"RARE"}
/give @s minecraft:diamond_sword{WeaponRarity:"EPIC"}
/give @s minecraft:diamond_sword{WeaponRarity:"LEGENDARY"}
/give @s minecraft:diamond_sword{WeaponRarity:"FORBIDDEN"}
```

個数を指定する場合：

```mcfunction
/give @s minecraft:diamond_sword{WeaponRarity:"LEGENDARY"} 1
```

値は大文字・小文字を区別しません。従来の数値形式も使用できます。

| 数値 | レアリティ |
|---:|---|
| `0` | `COMMON` |
| `1` | `UNCOMMON` |
| `2` | `RARE` |
| `3` | `EPIC` |
| `4` | `LEGENDARY` |
| `5` | `FORBIDDEN` |

```mcfunction
/give @s minecraft:netherite_sword{WeaponRarity:5}
```

存在しない名前やNBT型を指定した場合は独自レアリティとして扱わず、
そのアイテム本来のバニラレアリティへフォールバックします。

## Mixinによるバニラ連携

`ItemStackRarityMixin` が `ItemStack#getRarity()` の戻り値へ独自レアリティを反映します。
これにより、ツールチップ枠だけでなくバニラ側のレアリティ参照にも適用されます。

バニラには `EPIC` より上の値がないため、`LEGENDARY` と `FORBIDDEN` は
バニラAPI上では `EPIC` として返されます。独自ツールチップではそれぞれ金色と茨の枠が維持されます。

