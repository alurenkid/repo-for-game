# セリフのデータ構造

- **npc_id**: `str` - NPCのID
- **name**: `str` - NPCの名前
- **dialogues**: `dict` - NPCの対話に関する情報
  - **condition**: `list[bool]` - フラグ条件のリスト
  - **priority**: `integer` - 優先度
  - **nodes**: `list[node]` - 対話ノードのリスト
    - **id**: `str` - ノードのID
    - **text**: `list` - 対話のテキストリスト
      - **speaker**: `str` - 話者のID
      - **content**: `str` - 話者の内容
    - choices: `list[str]` - 選択肢分岐。ない場合は分岐しない。
    - next_id: `str | list[str]` - 次の対話ノード(選択肢ない場合はstrである場合はlist[str])。ない場合、これが最後のノード。
    - set_flag: `str` - trueにしたいフラグのid