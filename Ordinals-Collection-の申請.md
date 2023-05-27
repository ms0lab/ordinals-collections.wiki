# 概要
Ordinals collection に申請していく流れを記載していく

# 前提
- Ordinals wallet に既にNFTを追加していること
- Github アカンウトを持っていること

# 申請準備
## Ordinals Collection リポジトリのfork
https://github.com/ordinals-wallet/ordinals-collections

↑こちらのリンク先に遷移して、画面右上にある以下の `fork` をクリック。

<img width="587" alt="スクリーンショット_2023-05-23_19_06_10_ii" src="https://github.com/ms0lab/ordinals-collections/assets/1681506/29f22449-eb30-4e6f-a241-50676bfe54cc">

## collection 情報の作成
登録するにはjsonフォーマットのテキストが必要です。
作成するには、README にも記載されていますが、[こちら](https://ordinals-metadata-composer.vercel.app/) を利用すると後々のエラーを防げますよ。

# 申請登録
こちらは [genta_ikikata](https://twitter.com/genta_ikikata) さんという方が先行でドキュメントをまとめてくれているので、こちらを参考にして頂いた方が早いです。

https://note.com/genta_ikikata/n/ncd99e0abb58b

先駆者に感謝、ありがとうございます。

# 申請後
## 気にしておきたい確認ポイント
申請ページの下部の方に、赤バツが表示されていると申請自体通らないので、何かしら修正が必要な状況になります。
よくある状況としては以下があります。

- jsonフォーマットで用意した内容がフォーマット不正
  - 上部で記載したツールを使えば、ここは防げるはず
- id が間違っている（存在してない値を設定している）
- 古い状態のもの上で申請を出してる
  - fork したばかりであれば問題ないですが、以前forkしたものの更新してない場合、発生する可能性がある
  - `sync fork` が表示されていれば、こちらを押下して更新しておくのがオススメ
  - <img width="954" alt="スクリーンショット_2023-05-27_23_46_03_aaa" src="https://github.com/ms0lab/ordinals-collections/assets/1681506/4fda45be-90b9-4149-9e0d-d12f6479e71a">

## 申請してからは基本「待ち」になる（どれくらい時間がかかるかは分からない...）
- 申請してから申請自体が通るまでには、collections を管理してる「中の人」が対応するまでは動きがありません。待ちましょう。
- 申請が通り「Merged #1111.(数値は申請番号)」ようなメールが飛んでからも、実際のサイトに反映されるまでは時間がかかる場合があるので、ここも待ちになります。待ちましょう。

## Ordinals Collection の申請を出すよりも...
(2023/05/27現在)
これから新規でコレクションを用意しようとする場合、
Ordinals Collection 側から申請するよりも、[Magic Eden](https://magiceden.io/ordinals) 側から申請を出した方がコレクション化されるのが早い場合があります。