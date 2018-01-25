# To do
## share command
+ 予定を単一でなく，複数指定できるようにする必要あり
    + events コマンドを参考に

## filter
### redisに保存する形式
+ filter_id:{condition:{aaa}, process:{bbb}}
+ aaaは，要検討
	+ 指定できる全ての項目について，含む，含まない，など
	+ 村田さんの修論などを参考に
+ bbbは，method名
	+ 今は具体的なmethod名だが，今後は，いくつかのtemplete method を指定することになる

+ データ構造を考える必要あり
    + フィルタ名
    + 対象
    + 処理
+ フィルタを作成するコマンド? or 方法を考える必要あり

## action
### redisに保存する形式
+ action_id:{application:{aaa}, process:{bbb}, export:{ccc}}
+ aaaは，slack:channelや，mail:example@adressなど
    + 現在は，action_idとapplicationがほぼ同一のものとして扱われている
+ bbbは，method名
+ cccは，method名
	+ bbbとcccについて，現在は，合わせて一つのmethodなので，分割する必要あり
    + 内部的には，root methods がbbb と　ccc を合わせもっているので，root methods のみDBに保存してもよいかも

