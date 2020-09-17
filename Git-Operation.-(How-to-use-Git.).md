## ブランチの命名規則

|  ブランチ名  |  役割  |  派生元  |  マージ先  |
| ---- | ---- | ---- | ---- |
| master	 | 公開するものを置くブランチ	 | 	 |  |
| develop	 | 開発中のものを置くブランチ	 | master	 | master |
| release	 | 次にリリースするものを置くブランチ	 | develop	 | develop, master |
| feature-*	 | 新機能開発中に使うブランチ	 | develop	 | develop |
| hotfix-*	 | 公開中のもののバグ修正用ブランチ	 | master	 | develop, master |

参考：[Gitのブランチモデルについて](https://qiita.com/y-okudera/items/0b57830d2f56d1d51692)

## ブランチからローカルへのダウンロード
```
$ cd XXXXXXXX  #ローカルの任意のディレクトリに移動
$ git clone git@github.com:AWS-yuji/web_study.git #github からダウンロード

$ npm install  #Reactのインストール・反映
$ npm run build
$ npm start
→起動すれば成功
```

## ブランチの作成方法
### featureの作成
```
$ git branch #現在の位置がdevelopブランチか確認
$ git branch feature/(任意の名称) #feature作成
$ git checkout feature/(任意の名称) #移動

#改修後
$ git add . # サブディレクトリも含めたファイルをインデックス領域へアップ
$ git commit -m "message" # ローカルリポジトリへコミット
$ git push origin feature/(任意の名称) # feature/(任意の名称)ブランチの内容をoriginへアップロード
```

### developへのmerge
```
$ git checkout develop # featureブランチからdevelopへ移動
$ git merge feature/(任意の名称) # featureブランチをdevelopへマージ
$ git branch -d feature/(任意の名称) # featureブランチ削除
```

### masterへのmerge
```
$ git checkout master # masterブランチへ移動
$ git merge develop # developブランチをmasterブランチに取り込む
$ git push origin master # feature/(任意の名称)ブランチの内容をoriginへアップロード
```

参考：[git develop, feature branch作成からmergeするまで](https://qiita.com/Naoki206/items/e5520453f92dcd4274f1)