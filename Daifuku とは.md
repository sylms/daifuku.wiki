# Daifuku とは

[sylms Explorer](https://sylms-explorer.open.coins.tsukuba.ac.jp/)( 以下 `sylms`) のフロントエンド

## sylms Explorer の構成

現在、[sylms Explorer](https://sylms-explorer.open.coins.tsukuba.ac.jp/) にて動いているサービスは、

- フロントエンド
  - daifuku 
- バックエンド ( API サーバー )
  - azuki

となっている。

また、 azuki が 返すデータは csv2sql によってパース生成されている。