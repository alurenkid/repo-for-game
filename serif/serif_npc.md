# セリフのデータ構造(NPC対話)

- **npc_id**: `str` - NPCのID
- **name**: `str` - NPCの名前
- **dialogues**: `list[dict]` - NPCの対話に関する情報
  - **condition**: `list[str]` - フラグ条件のリスト
  - **priority**: `integer` - 優先度
  - **nodes**: `list[node]` - 対話ノードのリスト
    - **id**: `str` - ノードのID
    - **text**: `list` - 対話のテキストリスト
      - **speaker**: `str` - 話者のID
      - **content**: `str` - 話者の内容
      - portrait: `str` - 立ち絵のid。変化のときだけ、変化後のidを示す。ない場合は変化なし。
    - choices: `list[str]` - 選択肢分岐。ない場合は分岐しない。
    - next_id: `str | list[str]` - 次の対話ノード(選択肢ない場合はstrである場合はlist[str])。ない場合、これが最後のノード。
    - set_flag: `str` - trueにしたいフラグのid
    - end_conversation: `bool` - ここで対話が終了。ない場合はfalseで対話がそのまま次のノードへ続く。

## ゲーム側の管理
- flagの管理
- 各dialogue=オートマトンの状態管理