## item_modifiers.xmlに関するメモ
メモなので、間違いがあると思います。

### configsタグ
ここから、configsであることを示す。

### appendタグ
追加するクラスの定義。
ここでは、 xpath="/item_modifiers"

### item_modifierタグ
アイテム種類がアクセサリであることを定義。
#### nameタグ
アイテムの管理名
"modMeleeWoodSplitter2" 

#### installable_tagsタグ
="melee"
#### modifier_tags
="damageWood" 

#### type="attachment">

### property 
#### name
="UnlockedBy"

#### value
="modMeleeWoodSplitterSchematic"
    		<property name="Stacknumber" value="1"/> <property name="Group" value="Mods"/>
    		<property name="DropMeshfile" value="#Other/Items?Misc/sack_droppedPrefab.prefab"/>
            <property name="CustomIcon" value="flamethrowerTrap"/>
    		<effect_group tiered="false">
    			<passive_effect name="DamageModifier" operation="perc_add" value=".35" tags="wood"/>
    			<triggered_effect trigger="onSelfEquipStart" action="AddBuff" buff="buffHarvestXPBalance"/>
    			<triggered_effect trigger="onSelfEquipStop" action="RemoveBuff" buff="buffHarvestXPBalance"/>
    		</effect_group>
    		<property name="PickupJournalEntry" value="augmentGunsTip"/>
    	</item_modifier>

    </append>
</configs>
© 2020 