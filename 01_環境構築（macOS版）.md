編集に最終的に必要なリソースは以下の通りです．
- git
- Github CLI
- Docker Compose
- VSCode

すでに手元にインストールされている場合は読み飛ばしてください．

以下の作業は基本的にTerminalで進行します．

## Step 1. Homebrewのインストール
はじめにmacOS用のパッケージマネージャ（の一つ）であるHomebrewをインストールします．
以下のページのセットアップページを参考に，ターミナルを開いてセットアップしていきます．

https://brew.sh/


無事インストール出来た場合は
```bash
brew --version
Homebrew 4.1.16
```

といった形で `brew`コマンドが利用できるようになるはずです．

## 必要なリソースのインストール．
以下のコマンドを叩いて必要なリソースをインストールしていきます．

### Git
バージョン管理ツールです．
```bash
brew install git
```

### Github CLI
GitHubにある一部のプライベートリソースへのアクセスにはSSHの鍵登録などが別途必要になるのですが，以下のコマンドを利用してAuth Loginするようにすると楽です．
```bash
brew install gh
```

```bash
gh auth login
```


### VSCode
テキストエディタです．
他にも色々あって，好みがあれば，これでなくてもなんでもいいです．
```bash
brew install --cask visual-studio-code
```


### Docker && Docker Compose
Dockerです．サイト構築にあたり，手元の環境に本来はもっと色々落としてこないといけないのですが，煩わしいのでそれらを一括して仮想環境の中に勝手に構築してくれる便利なツールです．何を落としてくるかは基本的に`Dockerfile`というファイルの中に記載されています．

```bash
brew install --cask docker
```



