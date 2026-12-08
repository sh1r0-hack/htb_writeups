# Poison

| | |
|---|---|
| OS | Linux (FreeBSD 11.1) |
| Difficulty | Medium |
| 攻略日 | 2026-06 |
| 主要テクニック | LFI / 多重base64エンコードの復号 / VNC (localhost) ポートフォワード + パスワードファイル流用による root |

## Recon

ポート80に「Temporary website to test local .php scripts.」というフォーム。`ini.php`, `info.php`, `listfiles.php`, `phpinfo.php` をテストできる。

![](../img/Poison_01.png)

フォームに値を入れると `browse.php?file=<値>` に遷移し、`include()` のエラーからパスが露出する。

## Foothold

### LFI (browse.php)

`browse.php?file=` が入力をそのまま `include()` しており、LFI が成立。`/etc/passwd` を読むと FreeBSD で、シェル持ちユーザ `charix` が分かる。

![](../img/Poison_03.png)

バージョン: `Apache/2.4.29 (FreeBSD) PHP/5.6.32`, `FreeBSD 11.1-RELEASE`。

`listfiles.php` を読むと、同ディレクトリに `pwdbackup.txt` がある。

![](../img/Poison_04.png)

### 多重base64の復号 → charix

`pwdbackup.txt` は「少なくとも13回エンコードした」と書かれた長いbase64。13回デコードするとパスワードが出る。

```bash
secret='<base64 blob>'
for i in {1..13}; do secret=$(echo -n $secret | base64 -d); done
echo $secret        # => charix のパスワード
```

得たパスワードで SSH ログイン → user.txt。

> 補足: 「N回エンコードした」というヒントは素直にN回デコードするだけ。多重エンコードは暗号化ではないので、繰り返せば必ず平文に戻る。

## Privilege Escalation

### VNC (localhost:5901) の発見

charix のホームに中身の読めない `secret` ファイルがある。`ss`/プロセス確認で、ローカルの 5901 番で VNC が root として動作しているのが分かる。

SSH ポートフォワードで手元から VNC に接続する。

```
ssh -L 5901:127.0.0.1:5901 charix@10.129.1.254
```

### secret ファイルを VNC パスワードに流用 → root

`secret` は VNC のパスワードファイル。`vncviewer` の `-passwd` でこのファイルを指定して接続する。

```
vncviewer -passwd secret 127.0.0.1:5901
```

VNC は root セッションなので、そのまま root を取得。

> 補足: 読めないファイルも「何に使われるか」で価値が変わる。VNCのパスワードは専用形式のファイルで保持され、`-passwd <file>` で平文化せずそのまま認証に使える。中身が読めない＝無価値、と決めつけない。

## Lessons Learned

- `include()` にユーザ入力が入る実装は LFI。エラーメッセージからパス構造も分かる。
- 「N回エンコードした」系のヒントは、同じ回数デコードするだけ。多重エンコードは暗号ではない。
- 読めないファイルも用途で使える。VNCのパスワードファイルは `-passwd` で直接指定でき、復号不要。
- 外から見えない内部サービス（localhost:5901のVNC）はポートフォワードで到達し、権限昇格の起点になる。
