# ブランチの命名規則

|  ブランチ名  |  役割  |  派生元  |  マージ先  |
| ---- | ---- | ---- | ---- |
| master	 | 公開するものを置くブランチ	 | 	 |  |
| develop	 | 開発中のものを置くブランチ	 | master	 | master |
| release	 | 次にリリースするものを置くブランチ	 | develop	 | develop, master |
| feature-*	 | 新機能開発中に使うブランチ	 | develop	 | develop |
| hotfix-*	 | 公開中のもののバグ修正用ブランチ	 | master	 | develop, master |

参考：[Gitのブランチモデルについて](https://qiita.com/y-okudera/items/0b57830d2f56d1d51692)