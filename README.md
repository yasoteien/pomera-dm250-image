# pomera-dm250-image（ポメラ DM250 用の Debian 13 の SD イメージ）

キングジムのポメラ DM250（日本版）で Debian 13（trixie）を動かすための SD カードのイメージです。SD カードに書き込んで挿し、電源を入れれば起動します。

- 中身: Debian 13（trixie、armhf）、独自にビルドした Linux カーネル 7.3.8（Linux 7.3 ＋ DM250 用のパッチ）と U-Boot、日本語の表示と入力（ja_JP.UTF-8・日本語のフォント・Mozc・DM250 の JIS 配列。X とコンソールのどちらも半角/全角と Ctrl+Space で切り替え）、XFCE、FDTP 1.18（文章を書くためのツール。おすすめの設定を適用した状態）。
- おまけ: `rmp-jukebox`（USB の外部 MIDI 音源で MIDI・RCP などの曲を再生するプレーヤー）、`tenmaho2`・`tenmaho3`（ゲームの試作版）。この SD イメージにだけ入っています（下の「おまけ」）。
- 対象は **DM250 の日本版だけ**です。US 版（DM250US）・DM200 では使わないでください。
- 本体の内蔵メモリ（eMMC）には、既定では書き込みません（読み書き可能にした時だけ、文書の領域に書き込みます。下の「内蔵メモリの文書を読み書き可能にする」）。SD カードを抜けば、本体の純正のソフトで起動します。
- テスト版です。下の「免責」を読んでから使ってください。

バージョン: 2026.12.12（Release: https://github.com/yasoteien/pomera-dm250-image/releases/tag/v2026.12.12 ）

## 免責

- これはテスト版です。動作・品質・特定目的への適合性は保証しません（無保証です）。使うのは自己責任でお願いします。
- これを使って、ポメラの本体・SD カード・データに不具合や損失が起きても、私（yasoteien）は責任を負いません。
- キングジム、および ichinomoto 氏が ekesete.net（https://www.ekesete.net/log/?p=9565）で公開されている DM250 用 Debian 13 イメージとは関係のない、非公式の物です。両者に問い合わせないでください。

## 用意する物

- **8GB 以上の microSD カード**（4GB のカードには書き込めません）。書き込むとカードの中身はすべて消えます。
- SD カードを読み書きできる PC（Windows・Mac・Linux のどれか）。
- Release の `pomera-dm250-trixie-2026.12.12.img.xz` と `SHA256SUMS`。

## ダウンロードしたファイルを検証する（SHA-256）

`SHA256SUMS` には、`.img.xz`（ダウンロードするファイル）と、それを展開した `.img` の 2 行があります。ダウンロードした `.img.xz` のハッシュ値が、`SHA256SUMS` の `.img.xz` の行と同じ事を確認してください。

- Windows（PowerShell）: `Get-FileHash .\pomera-dm250-trixie-2026.12.12.img.xz -Algorithm SHA256`
- Mac: `shasum -a 256 -c --ignore-missing SHA256SUMS`
- Linux: `sha256sum -c --ignore-missing SHA256SUMS`

（`--ignore-missing` は、手元に無い `.img` の行を飛ばすためです。）このバージョンのハッシュ値は次のとおりです。

```
30ad8ddaa14e92993b5b5a7bc73c3bf9560f3f74dafff8a5728d4f935acab447  pomera-dm250-trixie-2026.12.12.img.xz
a39bc0fd2c36902833c6e7be9d9f78970af224996c2d41916b0b1813d0a72961  pomera-dm250-trixie-2026.12.12.img
```

## SD カードへの書き込み方法

### いちばん簡単な方法（Windows・Mac・Linux 共通）: Raspberry Pi Imager

Raspberry Pi Imager（https://www.raspberrypi.com/software/ ）は `.img.xz` を展開せずにそのまま書き込めます。

1. Raspberry Pi Imager をインストールして起動します。
2. 「デバイス」は選ばなくてかまいません（「No filtering」等のままで問題ありません）。
3. 「OS を選ぶ」の一覧のいちばん下の **「カスタムを使う」（Use custom）** を選び、ダウンロードした `pomera-dm250-trixie-2026.12.12.img.xz` を選びます。
4. 「ストレージを選ぶ」で、書き込む SD カードを選びます。**容量と名前を見て、ほかのディスクを選んでいない事を確認してください。**
5. 「OS のカスタマイズ（設定を編集する）」が表示されたら **「いいえ」** を選びます（このイメージは初回起動でユーザー名とパスワードを設定するため、Imager の設定は使いません）。
6. 書き込みと検証（ベリファイ）が終わったら、SD カードを取り出します。

### Linux で dd を使う方法

```
lsblk                          # SD カードのデバイス名（例: /dev/sdX）を容量で確認する
xz -dc pomera-dm250-trixie-2026.12.12.img.xz | sudo dd of=/dev/sdX bs=4M conv=fsync status=progress
```

### Mac で dd を使う方法

`xz` は Homebrew 等でインストールしてください（`brew install xz`）。

```
diskutil list                  # SD カードのデバイス名（例: /dev/diskN）を容量で確認する
diskutil unmountDisk /dev/diskN
xz -dc pomera-dm250-trixie-2026.12.12.img.xz | sudo dd of=/dev/rdiskN bs=4m conv=fsync
diskutil eject /dev/diskN
```

**注意: dd の `of=` の出力先を間違えると、そのディスク（PC の内蔵ディスクを含む）の中身が消えます。** 例の `sdX`・`diskN` はそのまま入力せず、必ず自分の SD カードのデバイス名に置き換えてください。迷う時は Raspberry Pi Imager を使ってください。

## 初回起動

SD カードを DM250 に挿し、電源を入れます。

1. 独自の U-Boot で起動し、初回起動では **SD カードの空き容量全体へ `/` パーティションが拡張され、末尾に swap（1GiB）が作成されます**（hibernate のイメージの保存先。普段は使いません。普段の swap はメモリを圧縮する zram 384MB です）。数十秒かかる事があります。
2. 日本語の画面で次を聞かれます。
   - ユーザー名とパスワード（**初期パスワードは設定されていません**。ここで決めた物だけが使えます）
   - Wi-Fi に接続するか（接続する時は nmtui の画面が出ます。下の「既知の問題・注意事項」）
3. 終わるとログインの画面になります。ログインした後、`fdtp` で FDTP、`startx` で XFCE、`fbterm` で日本語対応ターミナルが起動します（`fbterm` の中からは `startx` できません。`exit` で抜けてから実行してください）。

初回ログインの直後に、USB オーディオ機器のログ（`usb_set_interface failed (-110)`）が画面に出る事があります。音は普通に出ます。

初回起動は、信頼できる Wi-Fi で行い、強固なパスワードを設定してください。終わったら、電源に接続して、まず更新してください（下の「更新」）。

### 本体の内蔵メモリと純正の辞書（日本版 DM250 のみ）

初回起動でユーザーを作った後、本体の内蔵メモリの文書を **読み取り専用** で見られるようにし、純正の電子辞書と ATOK の固有名詞を Mozc に取り込みます（自動実行・操作不要）。日本版 DM250 である事を確認してから行い、確認できない時（ほかの機種・内蔵メモリが読めない等）は何もせず、ログインの時に案内を出します。

- 取り込んだ後の SD カードには、ATOK の固有名詞のコピー（Mozc の辞書）ができます。**その SD カードのコピーを人に渡さないでください。**
- 既定では、本体の内蔵メモリには書き込みません。

#### 内蔵メモリの文書を読み書き可能にする

既定は読み取り専用です。読み書き可能に切り替えると、Debian で編集した文書を本体の純正のソフトで開けます。切り替えるには、すべてのアプリで内蔵メモリのファイルを閉じた状態で、次のコマンドを実行してください。すぐに切り替わり、再起動後もこの設定が維持されます。

```
sudo sh /usr/share/fdtp/pomera/pomera_mount_internal.sh persist rw
```

- 書き込み中に電源が切れたり、本体がフリーズしたりすると、そのファイルが壊れる事があります。大事な文書は、先にバックアップを取っておいてください。
- 起動時に、前回の書き込みが正常に終わっていない状態が残っていた時だけ、`fsck.fat -n` でチェックします。自動では修復しません。問題が見つかった時は読み取り専用でマウントし、ログインの時に通知します。

読み取り専用に戻すには、同じく内蔵メモリのファイルを閉じた状態で、次のコマンドを実行してください。

```
sudo sh /usr/share/fdtp/pomera/pomera_mount_internal.sh persist
```

この設定は `sudo fdtp-pomera-setup` でも変えられますが、Wi-Fi の省電力や辞書など、ほかの設定もまとめて聞かれます。選択を誤るとほかの設定まで初期状態から変わってしまうため、内蔵メモリの設定だけを変える時は、上のコマンドを使ってください。

## おまけ

この SD イメージにだけ入っています（apt リポジトリには無く、更新は新しいバージョンのイメージで入ります）。説明は `/usr/share/doc/pomera-extras/README.ja.md` にあります。

| コマンド名 | 中身 | 動作環境 |
|---|---|---|
| `rmp-jukebox` | Retro MIDI Player の Pomera 版。USB でつないだ外部の MIDI 音源で、MIDI・RCP などの曲を再生する（内蔵音源での再生とネットワーク MIDI には非対応） | コンソール・X（メニューの「マルチメディア」） |
| `tenmaho2` | 転生魔法少女は忙しい 第2章（横スクロールのシューティング）の試作版 | コンソールだけ |
| `tenmaho3` | 転生魔法少女は忙しい 第3章（麻雀）の試作版 | コンソールだけ |

- `tenmaho2`・`tenmaho3` は画面に直接描画するため、X（XFCE）の上では動きません（「表示に失敗」と出て止まります）。X を終了してから起動してください。
- 音は USB オーディオ出力（動作を確認したのは Steinberg UR22C）から出ます。DM250 の USB ポートは 1 つなので、**USB のマウスがつながっていると、音声にノイズが入る事があります。** 再生中は USB のマウスを抜くか、Bluetooth のマウスを使ってください。
- 不要な場合は `sudo apt purge pomera-extras` で削除できます。

## ssh

**ssh は既定で無効です。** 使う時は、ポメラ上で次を実行します（sudo のパスワードを聞かれます）。

```
pomera-ssh on       # ssh を有効にし、接続先の IP アドレスを表示する
pomera-ssh off      # 無効にする
pomera-ssh status   # 現在の状態
```

root での ssh のログインはできません（`PermitRootLogin no`）。

## 更新

**自動更新はしません。** ログインの時に、まだインストールしていないセキュリティ更新（Debian の security の更新）の件数を通知します（数えるのは、最後に `apt update` した時の一覧からです。勝手に通信はしません）。更新は、電源に接続して次を実行します。

```
sudo apt update && sudo apt full-upgrade
```

- カーネルと U-Boot は、yasoteien/pomera-kernel の apt リポジトリ（https://yasoteien.github.io/pomera-kernel-apt/ 、署名つき）から、この操作で更新されます。次の起動で新しいカーネルを 1 回だけ試し、正常なら確定します（詳しくは https://github.com/yasoteien/pomera-kernel ）。
- 更新の途中で電池が切れた時は、次の起動で未完了の設定を修復します。修復できなかった時は、ログインの時に直し方を案内します。

## 既知の問題・注意事項

- **Wi-Fi は nmtui で設定します。** 項目の移動は **Tab キーと矢印キー**、決定は Enter です（画面にキーの説明は出ません）。あとから設定し直す時も `nmtui` を実行します。
- **DM250 の Wi-Fi は 2.4GHz だけです。** 5GHz のアクセスポイントは一覧に出ません。
- Bluetooth は初期状態で有効になっています。
- **ブラウザは NetSurf（軽量ブラウザ）が入っています。** Firefox はインストールしていません。`sudo apt install firefox-esr` でインストールすると 1〜2 ページなら開けますが重く（1 ページを開くのに約 50 秒、3 ページで約 610MB）、メモリ（1GB）が足りなくなりがちです。
- SD カードの中身と hibernate のイメージ（swap）は暗号化していません。SD カードをなくした時は、中の文書が読まれうると考えてください。
- ユーザーは `input` グループに入っています（FDTP がキーを直接読むため）。同じユーザーで動くほかのプログラムも、キー入力を読める事になります。
- FDTP の LocalSend のブラウザ経由の受信は暗号化されていません（同じ Wi-Fi の中で使ってください）。
- このイメージには、ソースを公開していないバイナリ（FDTP の `fdtp-dict`、純正の辞書を読む物）が 1 つ入っています（NOTICE.md）。
- 大事な文書は、SD カードのほかにもバックアップを取ってください。

## これから始める人・ほかのイメージを使っている人へ

- **これから始める人は、このイメージから始めてください。** 動作を確認しているのは、このイメージだけです。
- ichinomoto 氏のイメージに pomera-kernel や FDTP を apt でインストールして使っている人も、apt での更新は今までどおり届きます。ただし、その組み合わせでの動作は確認していません。このイメージへの移行を推奨します（移行の前に、ホームディレクトリの文書のバックアップを取ってください）。
- **2026.11.23・2026.11.28 版を使っている人は、このバージョンでの再書き込みを推奨します。** 再書き込みしなくても、カーネルは `sudo apt update && sudo apt upgrade` で 7.3 へ更新され、このバージョンで修正した不具合（X の日本語入力・半角/全角・upower ほか）は `sudo apt update && sudo apt install pomera-image-fixes` で直ります。おまけはイメージにだけ入っているので、再書き込みしないと入りません。
- 移行の手順はここには書きません。Debian 11 の環境をなるべく残して Debian 13 へ移した時の記事を、参考にしてみてください。

- ポメラ DM250 の Debian 11 環境をなるべく残して Debian 13 へ移行した大まかな手順: https://note.com/yasoteien/n/n2ea462876585

## 中身の出典とライセンス

[NOTICE.md](NOTICE.md) を見てください。変更履歴は [CHANGELOG.md](CHANGELOG.md) にあります。

英語の説明は [README.en.md](README.en.md) にあります（日本語が正です）。
