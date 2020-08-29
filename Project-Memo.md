#ブランチの命名規則

|  TH  |  TH  |  TH  |  TH  |
| ---- | ---- | ---- | ---- |
| master	 | 公開するものを置くブランチ	 | 	 |  |
| develop	 | 開発中のものを置くブランチ	 | master	 | master |
| release	 | 次にリリースするものを置くブランチ	 | develop	 | develop, master |
| feature-*	 | 新機能開発中に使うブランチ	 | develop	 | develop |
| hotfix-*	 | 公開中のもののバグ修正用ブランチ	 | master	 | develop, master |
