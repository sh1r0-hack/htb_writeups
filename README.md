# HackTheBox Writeups

HackTheBox で攻略した **Retired マシン** の学習用writeupをまとめたものです。
偵察から権限昇格までの攻撃チェーンと、「なぜその脆弱性が成立するのか」を重視して記録しています。

> flag (`user.txt` / `root.txt`) および攻略中に得た認証情報は、HTBの規約と学習目的の観点から伏せています (`<REDACTED>`)。

## マシン一覧

| Machine | OS | Difficulty | 主要テクニック |
|---|---|---|---|
| [Cap](writeups/linux/Cap.md) | Linux | Easy | IDOR / 平文認証情報 / `cap_setuid` 権限昇格 |
| [Shocker](writeups/linux/Shocker.md) | Linux | Easy | Shellshock (CVE-2014-6271) / sudo perl 権限昇格 |
| [Mirai](writeups/linux/mirai.md) | Linux | Easy | Pi-hole特定 / デフォルト認証情報 / sudo NOPASSWD:ALL |
| [Jerry](writeups/windows/Jerry.md) | Windows | Easy | Tomcat Manager 弱認証 / WAR デプロイ → SYSTEM |
| [Agile](writeups/linux/Agile.md) | Linux | Medium | LFI / Werkzeug PIN RCE / Chromeリモートデバッグ横移動 / CVE-2023-22809 (sudoedit) 権限昇格 |
| [Interpreter](writeups/linux/Interpreter.md) | Linux | Medium | Mirth Connect RCE (CVE-2023-43208) / PBKDF2ハッシュcrack / f-string eval injection (root) |
| [Dump](writeups/linux/Dump.md) | Linux | Medium | zip引数インジェクション / SQLite認証情報 / sudo tcpdump + update-motd.d 権限昇格 |
| [Pterodactyl](writeups/linux/Pterodactyl.md) | Linux | Hard | Pterodactyl Panel RCE (CVE-2025-49132) / env認証情報 / bcryptクラック / CUPS権限昇格 |
| [Poison](writeups/linux/Poison.md) | Linux | Medium | LFI / 多重base64復号 / VNC(localhost)ポートフォワードでroot |
| [Knife](writeups/linux/Knife.md) | Linux | Easy | PHP 8.1.0-dev バックドア (User-Agentt RCE) / sudo knife |
| [NodeBlog](writeups/linux/NodeBlog.md) | Linux | Medium | XXE / node-serialize デシリアライゼーションRCE / sudo ALL |
| [VariaType](writeups/linux/VariaType.md) | Linux | Hard | パストラバーサル / fontTools書き込みプリミティブ (CVE-2025-66034) / sudoスクリプトで authorized_keys 書き込み |
| [Hospital](writeups/windows/Hospital.md) | Windows+Linux | Medium | アップロード回避RCE / GameOver(lay) / Ghostscript (CVE-2023-36664) / 平文Administrator |
| [Nineveh](writeups/linux/Nineveh.md) | Linux | Medium | ログインブルートフォース / phpLiteAdmin + LFI によるRCE / chkrootkit権限昇格 |
| [Bastard](writeups/windows/Bastard.md) | Windows | Medium | Drupalgeddon2 (CVE-2018-7600) / MS10-059 カーネル権限昇格 |

## 構成

```
htb-writeups/
├── README.md
└── writeups/
    ├── linux/
    ├── windows/
    └── img/        # スクリーンショット
```

## 注記

- 本リポジトリは HTB の **Retired マシンのみ** を対象としています（Active マシンのwriteup公開は規約で禁止されているため）。
- 一部のマシンでは、作成当時スクリーンショットを外部 (imgur) に保存していたため画像が含まれていません。該当ページに注記しています。
