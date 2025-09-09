# セリフのデータ構造(イベント対話)

- **event_id**: `str` - イベントのID
- **name**: `str` - イベントの名前
  - **nodes**: `list[node]` - 対話ノードのリスト
    - **id**: `str` - ノードのID
    - **text**: `list` - 対話のテキストリスト
      - **speaker**: `str | null` - 話者のID。nullなら表示しない。
      - **content**: `str` - 話者の内容
      - portrait: `str` - 立ち絵のid。変化のときだけ、変化後のidを示す。ない場合は変化なし。初出なら描画して、その後初出・既出にかかわらずライトアップし、他のキャラをライトダウン。
      - cg: `str` - CGのID。変化のときだけ、変化後のidを示す。ない場合は変化なし。
      - show_cg: `Literal["sudden", normal]` - CGの出し方。suddenはいきなり出す。normalはゆっくり出す。
      - se: `str` - SEのID
      - condition: `list[str]` - この対話が話されるための条件。ない場合は出す。
    - choices: `list[str]` - 選択肢分岐。ない場合は分岐しない。
    - next_id: `str | list[str]` - 次の対話ノード(選択肢ない場合はstrである場合はlist[str])。ない場合、これが最後のノード。
    - set_flag: `str` - trueにしたいフラグのid
    - end_conversation: `bool` - ここで対話が終了。ない場合はfalseで対話がそのまま次のノードへ続く。

## ゲーム側の管理
- flagの管理
- 各dialogue=オートマトンの状態管理