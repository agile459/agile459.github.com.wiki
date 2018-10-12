_config.yml
を編集してみましたが、stylesheetの適用などエラーのままだったので...

と思ったところ、  
_layouts/  
のテンプレートが影響していたので削除しました。  

で、GitHub(フォーク先のgh-pagesブランチ)にコミットしたところ、  
非対応の twitter bootstrap が使われている様なエラー通知が来たので、  
assets/  
も削除します。

tags.html, categories.html が作られていて JB を読み込む様になっていたので、　　
JB を使わない形に手直し。

参考[3 Simple Steps To Setup Jekyll Categories And Tags](https://blog.webjeda.com/jekyll-categories/)

postやカテゴリーのループ処理は、  
[Displaying an index of postsPermalink](https://jekyllrb.com/docs/posts/#displaying-an-index-of-posts)
ここを参考にしました。

## postを追加しようとしてハマった。
[Jekyll の最新post が表示されない](https://amasuda.xyz/post/2017-10-18-jekyll-not-show-post/)
MDファイルのヘッダ部分に 
```
date: 2018-10-12 10:48:00 +0900
```
を追加すると生成されました。