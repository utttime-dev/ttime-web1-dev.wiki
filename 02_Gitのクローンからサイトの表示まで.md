以前のセットアップで必要なリソースを全てインストールできました．
まだコマンドがエラーで使えない，という場合はセットアップのページに戻って必要なリソースをインストールしてください．


## Git Cloneする
サイトをクローンします．現状高画質の写真などがドンとそのままこのサイトのフォルダの中に展開されているので，それらを落としてくるだけで10分程度時間がかかります．

```zsh
git clone https://github.com/utttime-dev/ttime-web1-dev.git
```

クローンが完了したら，クローンしたフォルダの中に移動します．

```zsh
cd ttime-web1-dev
```

その後，のちの操作を簡単にするため，GitHub CLIのデフォルトの変更の反映先をTtime-Web-Devにしておきます．
```zsh
gh repo set-default utttime-dev/ttime-web1-dev
```

CLIの基本操作などは以下のサイトなどを参照すると色々あります．

[CLI(CUI)の基本コマンド一覧](https://zenn.dev/odentravel/books/e69a157daeecb3/viewer/0e31bc#cli(cui)%E3%81%AE%E5%9F%BA%E6%9C%AC%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E4%B8%80%E8%A6%A7)


## サイトを立ち上げる．
先ほどクローンしたRepositoryの中に移動した場合，色々なファイルが置かれていると思います．

```
ls 
404.html CNAME Gemfile Gemfile.lock README.md _config.docker.yml
_config.yml _includes _layouts _posts _site
assets create_new_article.sh docker-compose.yml
index.md pages posts
```
その中に`docker-compose.yml`というのがあり，これがおいてある場所ではDocker Composeコマンドが利用できます．

```bash
docker compose up
```

以上のコマンドでWebサイトが今使っているコンピュータの中で立ち上がります．
一番最初だけは必要なリソースを勝手にダウンロードするので少し時間がかかりますが，次回以降は数十秒で完了するはずです．

```bash
ttime-web1-dev-site-1   |  Auto-regeneration: enabled for '/srv/jekyll'
ttime-web1-dev-site-1   |     Server address: http://0.0.0.0:4000/
ttime-web1-dev-site-1   |   Server running... press ctrl-c to stop.
ttime-web1-dev-build-1  |        Jekyll Feed: Generating feed for posts
ttime-web1-dev-build-1  |                     done in 2.269 seconds.
ttime-web1-dev-build-1  |  Auto-regeneration: disabled. Use --watch to enable.
ttime-web1-dev-build-1 exited with code 0
```
以下の文言が見えたら，
[http://localhost:4000](http://localhost:4000)
にアクセスするとサイトが見えるはずです．

