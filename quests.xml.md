## quests.xmlに関するメモ

### questタグ
    <quest id="クエストチャレンジID">
    ～～～
    </quest>
クエストチャレンジIDは、アイテム呼び出しで使います。

#### propertyタグ
    <property name="group_name_key" value="quest_Transfusion"/>
    <property name="name_key" value="quest_Transfusion"/>
    <property name="subtitle_key" value="quest_Transfusion_subtitle"/>
    <property name="description_key" value="quest_Transfusion_description"/>
    <property name="icon" value="ui_game_symbol_hammer"/>
    <property name="category_key" value="challenge"/>
    <property name="offer_key" value="quest_Transfusion_offer"/>
    <property name="shareable" value="false"/>
    <property name="repeatable" value="true"/>

|property|意味|
|----|----|
|group_name_key|Localization.txt|
|name_key|Localization.txt|
|subtitle_key|Localization.txt|
|description_key|Localization.txt|
|icon|アイコン|
|category_key|challengeかquest|
|offer_key|Localization.txt|
|shareable|共有可能かどうか|
|repeatable|何度もできるかどうか|

### objectiveタグ

#### propertyタグ






