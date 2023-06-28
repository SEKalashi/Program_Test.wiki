■Gitコマンド
git log --oneline -n 3  commitを一行ずつ最新3つを表示
　
git commit --amend -m "コミットメッセージ"  直前のコミットメッセージを修正する
git reset HEAD~ HEADとインデックスを元に戻す
git reset --hard HEAD~ HEADとインデックスとワークツリーも元に戻す
git reset --hard 996d0aa7f768a43871b95d9585c568a1069ccaf9  特定のコミットを元に戻す
　
git reflog  git操作履歴(git reset を含む)を一行ずつ表示
git reset HEAD@{該当番号 or commit番号} 誤ったgit resetを引数指定するとresetを戻せる
　
git branch -m <ブランチ名>  ローカルブランチ名を変更
git branch -d <ブランチ名>  ローカルブランチを削除
git push origin :<ブランチ名>  最初にremoteへpushしたブランチを削除
git push origin --delete <ブランチ名>  リモートブランチを削除
git reset HEAD@{該当番号 or commit番号} 誤った削除を引数指定するとブランチを戻せる
　
git remote -v  originブランチURLを確認
git push -f origin <ブランチ名>  強制的にリモートブランチにpushする
　
git rebase --abort  A
git rebase -i HEAD~3 まとめるcommitをsquashとする
　　pick 491zf18 Update ###
　　squash 391ca25 Update ###
　　squash 996d0aa Update ### 
