## Local -> Ttime-Web-Devへの変更の反映
ローカル環境でWeb記事の編集が完了したら内容をGitHubに上げていきます．
まずは作業ブランチを切って

```bash
git switch -c feat/add-new-article  ## feat/add-new-articleの部分はブランチ名です．わかりやすいブランチ名をつけると良いです．
```

Commitしたいファイルを追加して，

```bash
git add ./_posts ## ./_postsフォルダの中身をコミット対象にしたい場合はこれ
# git add -A ## 全てのファイルをコミット対象にしたい場合はこれ

```

コミットメッセージと共にコミットします
```bash
git commit -m "Add new article"
```


完了したらGitHubへPull Requestを出します．
```bash
gh pr create --base main
```

## Ttime-Web-Dev上での内容の確認
その内容を確認して問題なければマージして下さい．

mainブランチに対して追加された変更がTtime-Devの方で公開されているページに対して生成されます．

[https://utttime-dev.github.io/](https://utttime-dev.github.io/)


この段階で内容について精査した後，本番サイトにPull Requestを出すと良いです．


## Ttime-Web-DevからTtime-Webへの変更の反映

本番サイトへのPRは以下のボタンをクリックすることで行えます．

<img width="1516" alt="image" src="https://github.com/utttime-dev/ttime-web1-dev/assets/40206149/ff705efc-73d9-4d2e-b800-a3de2a5ea4d1">

同様に本番サイト側で内容を確認し，問題がなければマージという手順を踏むとサイトが更新されます．