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
"modMeleeWoodSplitter2" 

#### installable_tagsプロパティ
どのアイテムに装着できるか。  
="melee" 

#### modifier_tagsプロパティ
="damageWood" 

#### typeプロパティ
="attachment"

### propertyタグ
#### name 
設定値名
UnlockedBy 
Stacknumber 
Group 
DropMeshfile
CustomIcon

#### value
設定値
modMeleeWoodSplitterSchematic

### effect_group

#### tiered

### passive_effectタグ
#### name

DamageModifier

#### operation
perc_add

#### tags

