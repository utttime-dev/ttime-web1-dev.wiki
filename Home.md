# はじめに
TTime!のサイト構築を行うGitHub Repositoryです．
Static Site Generateorの一種であるJekyllおよびGitHub Pagesという無料の静的サイト公開ツールを利用して管理されています．

本Wikiではサイトの管理手順を順を追って説明していきます．
基本的にはMacOSでの環境構築手法を記載していますがWindows版要望があれば @m12watanabe1aまでお願いします．
また，記載に不備があれば同様に @m12watanabe1aまでお願いします．

# サイトの構成

## 本番ページ
Ttimeのページとして運用されている本番ページです．
- [https://ttime.net/](https://ttime.net/)

## 開発用ページ
誰からでも内容を確認することができます．本Repositoryの`main`ブランチの内容が公開されます．
公開内容の事前確認等に使用します．

- [https://utttime-dev.github.io/](https://utttime-dev.github.io/)

## ローカルサイト
手元のコンピュータでサイトを立ち上げます．手元のパソコンからしか実行内容を確認することができません．
ローカルサイトの立ち上げ方法に関しては，本Wikiで別途記載しているため，そちらを参照してください．
記事のドラフトを追加する際に，手元で表示内容を確認するために利用します．

URLは基本的に以下のいずれかであるはずです．
- [http://localhost:4000](http://localhost:4000)
- [http://0.0.0.0:4000](http://0.0.0.0:4000)
- [http://127.0.0.1:4000](http://127.0.0.1:4000)