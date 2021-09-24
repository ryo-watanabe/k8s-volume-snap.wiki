## Notes on 2021/04
- restic で snapshot が失敗や途中終了した場合に同 repository 内の snapshot の削除をしようとすると"the unlock command can be used to remove stale locks" などのエラーで操作不可となる。（新しいスナップショットの取得、およびそれを使ったリストアは可）
- restic repository のパスワードがすぐに分からないのが運用上不便？　←セキュリティ的には良い
## Notes on 2020/12
- バグ：backup 以外の job にも toleration が入る ⇒ 管理クラスタの master で list snapshot job が上がってしまうと minio に繋がらなかったりする ⇒ 修正して動作確認済み　⇒　ryo-watanabe/k8s-volume-snap にはマージ済み【2021/01/04】
https://github.com/ryo-watanabe/k8s-volume-snap/commit/7f8821bc65e00270ce940bf14b5d2ccebde15eb5
- リトライのタイムアウトは60分に設定されているが、PV毎の backup/restore job のタイムアウトが仮の固定値（30分）になってたので設定できるようにするべき

