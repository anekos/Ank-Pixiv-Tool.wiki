#Ank Pixiv Tool 設定

##ダウンロード

##ファイル名

###保存時ファイル名

####サイトごとに保存先フォルダを分ける設定

* **?site-name?** を指定するとサイト固有の文字列に置換される

####マンガ保存時のサブフォルダ作成に関する設定

|設定例|マンガ保存時のサブディレクトリ|備考|
|---|---|---|
|?memoized-name? - ?title?|あり|旧デフォルト値|
|?memoized-name? - ?title?/#page-number#|あり||
|?memoized-name? - ?title? #page-number#|無し||
|?memoized-name?/#page-number#/?title?|NG|ラストノード以外での「#page-number#」指定は不可|

* イラストの場合は「#page-number#」は無視される（#page-number#の前に空白文字がある場合はそれも無視される）

###代替ファイル名

##ビュアー

##その他

#ツールバーアイコン

* ツールバーアイコンは、対応しているサイト以外ではグレーアウトして利用不可となる
