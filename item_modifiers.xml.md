
***
## item_modifiers.xmlに関するメモ
メモなので、間違いがあると思います。

### configsタグ
ここから、configsであることを示す。

### appendタグ
追加するクラスの定義。
ここでは、 xpath="/item_modifiers"

### item_modifierタグ
アイテム種類がアクセサリであることを定義。

#### nameプロパティ
アイテムの管理名
modMeleeWoodSplitter2

#### installable_tagsプロパティ
どのアイテムに装着できるか。  

| 値  | 意味 |
| --- | ---- |
| melee  | 近接武器  |

#### modifier_tagsプロパティ
damageWood

#### typeプロパティ
attachment

### propertyタグ
#### name 
設定値名
| 値  | 意味 |
| --- | ---- |
|  UnlockedBy | クリエイト条件  |
|  Stacknumber | 1スタック量  |
|  Group |   |
|  DropMeshfile | 落とした時のモデル  |
|  CustomIcon  | アイコン  |
|  BarrelScale |   |
|  ScopeCameraOffset |   |
|  SellableToTrader |   |
|  DescriptionKey |   |
 
#### value
設定値
modMeleeWoodSplitterSchematic

### effect_group

#### tiered

### passive_effectタグ
#### name
| 値  | 意味 |
| --- | ---- |
| DamageModifier |  |
| BlockDamage |  |
| DamageModifier |  |
| MaxRange | ---- |
| MaxRange | ---- |
| MaxRange | ---- |
| MaxRange | ---- |
| MaxRange | ---- |
| MaxRange | ---- |
| MaxRange | ---- |
| MaxRange | ---- |

#### operation
perc_add

#### tags

