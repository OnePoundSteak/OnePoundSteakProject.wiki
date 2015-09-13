Welcome to the OnePoundSteakProject wiki!

このリポジトリは
チーム"One Pound Steak"の旅のお供アプリです。
現在はプロトタイプ
徐々に更新していく予定

****チームメンバー****

創始者及びリーダー:**洲崎智仁**(SUZAKI TOMOHITO)
この"1 ポンドステーキ(1 pounds Steak)"のリーダーであり, 今回のあいちゃれに挑む青いつな
ぎをきた青年である.そうだ,KYOTO に行こう.

大坂の人:**矢谷圭朗**(YATANI YOSHIRO)
この"1 ポンドステーキ(1 pounds Steak)"の大坂の人担当でありSUZAKI とは大学R が同じ
である. そうだ, OSAKA に行こう.

中継係及び議事録の著者:**本田　新**(HONDA ARATA)
この"1 ポンドステーキ(1 pounds Steak)"の中継係及び議事録の著者.
あぁ, 肉が食いたい.

****ソースの場所****

app->src->main
1. javaファイル(OnePoundSteakProject/app/src/main/java/honda/onepoundsteakproject/)
* **InputMain.java**

入力を受け取る画面。
お金、時間、GPSからの緯度経度を取得し、
Intentを使い、OutputMain.javaに遷移する.

* **OutputMain.java**

InputMain.javaから受け取ったお金、時間、GPSからの緯度経度
を使い、最適な観光地リストを返すメソッドから
ListViewを使い、表示させる。
クリックすると取得した緯度経度、観光地の緯度経度を
MapsActivity.javaにIntentで遷移する予定
0912の段階ではボタンで表示させている。(要更新)

* **SpotInf.java**

観光地の地名、緯度、経度、及び評価値を代入するクラス

* **OperateSpotInf.java**

SpotInfクラスをArrayListに格納する。
格納したリストは0912の段階ではベタうち。

* **MapsActivity.java**

現在は空であるがここにOutputMain.javaから取得した緯度経度及び
観光地の緯度経度からGoogleMapに引き渡し、ナビを開始させる予定