# セリフのデータ構造

- **npc_id**: `string` - NPCのID
- **name**: `string` - NPCの名前
- **dialogues**: `dict` - NPCの対話に関する情報
  - **condition**: `list[bool]` - フラグ条件のリスト
  - **priority**: `integer` - 優先度
  - **nodes**: `list[node]` - 対話ノードのリスト
    - **id**: `string` - ノードのID
    - **text**: `list` - 対話のテキストリスト
        - **speaker**: `string` - 話者のID
        - **content**: `string` - 話者の内容