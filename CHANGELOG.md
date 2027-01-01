# 変更履歴

この変更履歴は [Keep a Changelog](https://keepachangelog.com/ja/1.1.0/) の形で書きます。バージョンは公開の日付（`YYYY.MM.DD`、同じ日の再リリースは `.1`）です。

**テスト版です。無保証で、使うのは自己責任です。** キングジム、および ichinomoto 氏が ekesete.net で公開されている DM250 用 Debian 13 イメージとは関係のない、非公式の物です（README の「免責」）。

## [2027.01.01] - 2027-01-01

**apt リポジトリの署名鍵を RSA 4096 へ移行しました。** あわせて、`rmp-jukebox` のドラムの不具合を修正しました。

### すでに使っている方へ

- **イメージを書き込み直さなくても、apt で更新できます。** 文書や設定はそのまま残ります。再起動は不要です（カーネルが更新される場合を除きます）。

  ```sh
  sudo apt update && sudo apt full-upgrade
  ```

- **2027 年のうちに、一度は更新してください。** 2028 年 1 月 1 日からは RSA 4096 の鍵だけで署名する予定です。2027 年のうちに更新していないと、2028 年からは `apt update` が署名エラーで失敗します。この移行は、カーネルや FDTP などを配布しているリポジトリの鍵（`pomera-archive-keyring`）の話で、更新時に自動で切り替わります。Debian プロジェクトの鍵（`debian-archive-keyring`）は対象外です。どちらの鍵も、手動で削除しないでください。
- `rmp-jukebox` は apt では更新されません。1.7.1 を使うには、文書や設定をバックアップしてから、このイメージを書き込み直してください。

### 変更

- apt リポジトリの署名鍵を Ed25519 から RSA 4096 へ移行しました。米国の標準化機関 NIST が、2028 年以降は Ed25519 による新規の署名を認めない方針を示したためです。このイメージと、apt で更新した環境には、RSA 4096 の公開鍵だけが入ります。まだ更新していない環境のために、2027 年 12 月 31 日までは Ed25519 の鍵でも並行して署名します。移行の予定は [pomera-kernel の README](https://github.com/yasoteien/pomera-kernel#readme) の「apt リポジトリの署名の鍵」を参照してください。
- `pomera-kernel` 2027.01.01: 新しい公開鍵のパッケージ `pomera-archive-keyring` を追加しました。カーネル本体は 2026.12.29 と同じです。
- FDTP 1.24: 新しい公開鍵に対応しました。機能は 1.23 と同じです。
- `pomera-rtpmidi` 1.0.1: ネットワーク経由で受信するときの音の遅延を低減しました。
- Debian 13 のパッケージは、2027 年 1 月 1 日時点のものです（前回のイメージからの更新は `linux-libc-dev` だけです）。

`pomera-stock`、`px68k-pomera`、`pomera-torne`、`pometerm`、ゲーム（`tenmaho2`〜`tenmaho6`）は、前回のイメージ（2026.12.31）と同じバージョンです。

### 修正

- `rmp-jukebox` 1.7.1: FluidSynth で XG 対応の曲を再生すると、ドラムがピアノの音になることがある問題を修正しました。

### 実機で確認したこと

- このイメージと同じ構成の確認用イメージを SD カードに書き込み、起動、初回起動時の自動設定、Wi-Fi の接続、再起動、RSA 4096 の公開鍵だけでの `apt update`、FDTP の動画再生、`rmp-jukebox` のサンプル曲（動画付き）の再生、`px68k-pomera`・純正エディタ・XFCE の起動と終了を確認しました。

### 確認していないこと

- 公開用イメージのファイルそのものを SD カードに書き込んでの起動は、確認していません。確認用イメージとの違いは、確認用のユーザーや Wi-Fi の設定などです。
- `rmp-jukebox` 1.7.1 で修正した XG 対応の曲のドラムは、データ上で確認しました。音を聴いての確認はしていません。

### English

- The signing key of the apt repositories changed from Ed25519 to RSA 4096, because NIST no longer allows new signatures with Ed25519 after 2027. This image holds only the RSA 4096 public key. On an existing card, run `sudo apt update && sudo apt full-upgrade` at least once during 2027; this is about the key of our repositories (`pomera-archive-keyring`), not Debian's own keys (`debian-archive-keyring`); do not remove either by hand.
- `rmp-jukebox` 1.7.1: fixed XG songs playing drums as piano on FluidSynth. It is only in the image (apt does not update it).
- `pomera-rtpmidi` 1.0.1: less delay when receiving over the network. FDTP 1.24 and `pomera-kernel` 2027.01.01 support the new key; the kernel itself is the same as in 2026.12.29.
- Debian 13 packages are as of January 1, 2027 (only `linux-libc-dev` changed since the previous image).
- Checked on a DM250 with a test image of the same contents: boot, the automatic first-boot setup, Wi-Fi, a reboot, `apt update` with only the RSA 4096 public key, FDTP video, the `rmp-jukebox` sample song with video, `px68k-pomera`, the stock editor and XFCE. The public image file itself has not been booted on a real device.

## [2026.12.31] - 2026-12-31

**ポメラ専用の日本語対応ターミナル `pometerm` を収録し、Debian のパッケージを 2026 年 12 月 31 日時点のものに更新しました。**

### すでに使っている方へ

- **イメージを書き込み直さなくても、apt で更新できます。** 文書や設定はそのまま残ります。`pometerm` は、これまでのイメージには入っていないので、次のコマンドでインストールしてください。

  ```sh
  sudo apt update && sudo apt full-upgrade
  sudo apt install pometerm
  sudo reboot
  ```

### 追加

- `pometerm` 1.0.2: ポメラ専用の日本語対応ターミナルを収録しました。コンソールで `pometerm` を実行すると起動します。タブで複数の画面を切り替えられ、日本語入力（Mozc）、壁紙、5 段階の文字サイズに対応しています。使い方は `man pometerm` で確認できます。これまでの `fbterm` も引き続き使えます。

### 変更

- `pomera-kernel` 2026.12.30: Wi-Fi の通信中に Bluetooth の音が途切れる問題を軽減しました。カーネル本体は 2026.12.29 と同じです。
- Debian 13 のパッケージを、セキュリティ修正を含む最新バージョンに更新しました（sudo、wpasupplicant、Emacs など）。
- ログイン後のコンソールの案内に記載するターミナルを、`fbterm` から `pometerm` に変更しました。

FDTP、`pomera-stock`、`px68k-pomera`、`pomera-torne`、`pomera-rtpmidi`、おまけ（`rmp-jukebox`・`tenmaho2`〜`tenmaho6`）は、2026.12.29 と同じバージョンです。

### 実機で確認したこと

- このイメージと同じ構成の確認用イメージを SD カードに書き込み、起動、初回起動時の自動設定、Wi-Fi の接続、再起動、FDTP の動画再生、`rmp-jukebox` のサンプル曲（動画付き）の再生、`px68k-pomera`・`pometerm`・純正エディタ・XFCE の起動、`apt update` を確認しました。収録した独自のパッケージ 10 個のファイルが、公開用のイメージと同じであることも確認しました。

### 確認していないこと

- 公開用イメージのファイルそのものを SD カードに書き込んでの起動は、確認していません。確認用イメージとの違いは、確認用のユーザーや Wi-Fi の設定などです。
- ユーザー名、パスワード、Wi-Fi を画面で入力する初期設定は、このバージョンでは実機で確認していません（手順はこれまでと同じです）。

### English

- Added `pometerm` 1.0.2, a terminal made for the Pomera, with tabs, Japanese input (Mozc), wallpapers and five text sizes. Run `pometerm` on the console; see `man pometerm`. `fbterm` is still included. On an existing card, install it with `sudo apt install pometerm`.
- `pomera-kernel` 2026.12.30: fewer Bluetooth audio dropouts while Wi-Fi is in use.
- Debian 13 packages updated, including security updates.
- Checked on a DM250 with a test image of the same contents: boot, the automatic first-boot setup, Wi-Fi, a reboot, FDTP video, the `rmp-jukebox` sample song with video, `px68k-pomera`, `pometerm`, the stock editor, XFCE and `apt update`. The public image file itself has not been booted on a real device.

## [2026.12.29] - 2026-12-29

**PlayStation 3 用の地上デジタルチューナー「torne（トルネ）」をつなぐと、ポメラでワンセグ放送を見られるようになりました。** 映像はワンセグ（320×180）です。フルセグの視聴と録画には対応していません。torne 本体のほかに、テレビのアンテナ線と、セルフパワー（外部給電）の USB ハブが必要です。使い方は README の「テレビ（ワンセグ）」にあります。

**DM250 の SoC（Rockchip RK3128）に内蔵されている動画デコーダーや表示コントローラーなど、これまで未使用だったハードウェアを使えるようにしました。** `rmp-jukebox` で動画付きの曲（RMP 形式、H.264・H.265）を再生できるようになり、FDTP では MP4・MOV の動画を開けるようになりました。FDTP・X68000 エミュレーター・ゲームは、画面表示にかかる CPU や GPU の負荷が減りました。

### すでに使っている方へ

- **イメージを書き込み直さなくても、カーネル・FDTP・`pomera-stock`・`px68k-pomera` は apt で更新できます。** 次のコマンドで更新し、再起動してください。文書や設定はそのまま残ります。

  ```sh
  sudo apt update && sudo apt full-upgrade
  sudo reboot
  ```

- 2026.12.13 より前のイメージには `px68k-pomera` が入っていません。使う場合は `sudo apt install px68k-pomera` でインストールしてください。
- **`rmp-jukebox` と `tenmaho2`〜`tenmaho6` の新しいバージョンは、このイメージにだけ入っています。** これらは apt では更新されません。お使いのイメージに入っているバージョンは、カーネルの更新後もそのまま使えます。新しいバージョンを使うには、このイメージを SD カードに書き込んでください（SD カードの内容はすべて消えます。先に文書をバックアップしてください）。

| 項目 | apt で更新 | このイメージの書き込み |
|---|---|---|
| `pomera-kernel` 2026.12.29（ハードウェアのドライバー、連続メモリ 96MB） | ○ | ○ |
| FDTP 1.23（動画再生には、カーネルの更新も必要） | ○ | ○ |
| ワンセグの視聴（`pomera-torne` 1.0.0。カーネルの更新も必要） | ○（`sudo apt install pomera-torne` でインストール。Alt+t で起動するには、`~/.fdtprc` に `bind @t EXEC "pomera-torne"` と書く） | ○ |
| `pomera-stock` 1.0.4 | ○ | ○ |
| `px68k-pomera` 2026.12.29 | ○ | ○ |
| XFCE の影と半透明の効果をオフにする設定 | ×（下の「変更」にある設定項目のチェックを外すと、オフにできます） | ○（新しく作るユーザー） |
| `rmp-jukebox` 1.7.0（動画再生など） | × | ○ |
| `tenmaho2`〜`tenmaho6` の描画の改善 | × | ○ |
| サンプル曲「ページをめくれば」 | ×（[GitHub](https://github.com/yasoteien/RetroMIDIPlayer-Samples) で配布） | ○ |

### 追加

- `pomera-torne` 1.0.0: torne で受信したワンセグ放送を、コンソールの全画面で見るためのソフトです。映像は SoC の動画デコーダーで再生し、音は USB オーディオ機器から出します。局は、画面の一覧か数字キー（テレビのリモコンと同じ番号）で選びます。最大 8 日分の番組表も表示できます。
- FDTP: ファイル一覧で Alt+t を押すと `pomera-torne` が起動するように、初期設定（`/etc/fdtprc`）を追加しました。
- `pomera-kernel` 2026.12.29: torne のドライバーを追加しました（[torne_drv](https://github.com/mihalinn/torne_drv) を DM250 用に修正したもの）。
- `pomera-kernel` 2026.12.29: 次のハードウェアのドライバーを追加しました。必要になった時に自動で使われるので、設定は不要です。
  - H.264・MPEG-2・VP8・JPEG のデコーダー（VPU）と、H.265 のデコーダー
  - 画像の拡大・縮小、合成、塗りつぶしを行う 2D アクセラレーター（RGA）
  - 表示コントローラー（VOP）の機能（BT.709 の色変換、半透明合成の方式の指定、ガンマテーブル）
- FDTP 1.23: ファイル一覧で動画ファイル（`.mp4`・`.mov`・`.m4v`）を選んで v キーか Enter キーを押すと、全画面で再生できるようになりました。H.264 と H.265（8 ビット、1920×1080 まで）に対応しています。約 12 秒先まで読み込みながら再生するので、SD カードへの書き込み中でも映像が止まりにくくなっています。
- FDTP 1.23: キーに好きなソフトの起動を割り当てられるようにしました。設定ファイル `~/.fdtprc` に `bind キー EXEC "コマンド"` の形で書きます。例えば、コマンドを `x68` にすると X68000 エミュレーターが起動し、終了すると一覧に戻ります。
- `rmp-jukebox` 1.7.0: RMP 形式の動画（H.264・H.265）の再生に対応しました（これまでのイメージでは非対応）。
- `rmp-jukebox` 1.7.0: 起動時に動画と歌詞の画面で始める `--wrd` オプションを追加しました。
- `rmp-jukebox` 1.7.0: サンプル曲「ページをめくれば」（約 1 分 50 秒、H.265 の動画と歌声つき）を `/opt/rmp-jukebox/songs/` に収録しました。使い方は README の「おまけ」にあります。

### 変更

- FDTP 1.23: 画面の表示を GPU から表示コントローラーに切り替え、画像の表示とスクロールの処理を軽くしました。USB オーディオ機器が応答しなくなった時に、読み上げの処理で画面の操作が止まらないようにしました。
- `px68k-pomera` 2026.12.29: 画面の拡大と表示を、GPU から表示コントローラーに切り替えました。拡大の見え方は、これまでと同じです。なめらかに拡大するオプションも追加しました（例: `X68OPTS="--scale smooth" x68 ch68`）。
- `rmp-jukebox` 1.7.0: 動画と歌詞の画面を閉じても、曲に付いている歌声が鳴り続けるようにしました。USB オーディオ機器が応答しなくなった時は、演奏を続けたまま自動でつなぎ直します。
- `tenmaho2`〜`tenmaho6`: 画面に変化がない間は再描画しないようにしました。`tenmaho4`（第4章）と、`tenmaho6`（第6章）のフィールドやボス戦などでは、背景を 75% の解像度で描画して拡大します（文字とウィンドウの解像度は変わりません）。
- XFCE: ウィンドウの影と半透明の効果を、初期設定でオフにしました（ウィンドウを動かす時の GPU と CPU の負荷が減ります）。オンに戻すには、設定マネージャーの「ウィンドウマネージャー（詳細）」で、「コンポジット処理」タブの「ディスプレイのコンポジット処理を有効にする」にチェックを入れます。
- `pomera-stock` 1.0.4: 純正エディタの画面表示の処理を軽くしました。
- 動画デコーダーなどが使用する連続メモリを、64MB から 96MB に増やしました。未使用の間は、通常のメモリとして利用されます。

### 修正

- `pomera-kernel` 2026.12.29: CPU がメモリに大量のデータを一度に書き込んだ時などに、画面の表示が一瞬、縦にずれることがある問題を修正しました。
- `pomera-stock` 1.0.4: 純正エディタで速く入力した時に、文字が抜けることがある問題を修正しました。「っ」「ん」や Enter キーなど、同じキーを素早く 2 回押した時に起きやすい問題でした。
- FDTP 1.23: アニメーション GIF が 1 秒に 1 コマしか進まない不具合を修正しました。
- `px68k-pomera` 2026.12.29: FD に書き込んだ内容が、エミュレーターを終了すると失われる問題を修正しました。終了時や FD の入れ替え時に、FD イメージへ保存します。D88 形式の FD イメージをフォーマットすると、使用できなくなる問題も修正しました。

### 実機で確認したこと

- torne のドライバー（`pomera-kernel` 2026.12.29）: torne をつなぐと自動で読み込まれることを確認しました。60 秒間の受信でデータの抜けはなく、同じ USB ハブにつないだ Steinberg UR22C で同時に音声を再生しても、再生の遅れはありませんでした（無音のデータで、1 回ずつ測定）。
- `pomera-torne` 1.0.0: 受信できた 10 局の視聴と切り替え（映像が出るまで約 2.5〜4.3 秒）、局の自動検索（約 3 分）、番組表の取得（10 局で約 5 分、最大 8 日分）、スリープからの復帰（約 6 秒で受信を自動的に再開。2 回）、FDTP からの Alt+t による起動と、終了を確認しました。開発中のバージョンでは、8 分間の連続再生でコマ落ちが 1 回、音の途切れはありませんでした。

- このイメージと同じ構成の確認用イメージを SD カードに書き込み、起動、初回起動時の自動設定、Wi-Fi の接続、再起動を確認しました。FDTP の動画再生、サンプル曲の再生、`px68k-pomera` と XFCE の起動、`apt update` も確認しました。

次の結果は、検証用の SD カード（Debian 13）に各パッケージのファイルを入れて確認したものです。

- `pomera-kernel` 2026.12.29: apt での 2026.12.25 からの更新、前のカーネルへの切り戻し、ハイバネートからの復帰ができることを確認しました。H.264 と H.265 の 720p の動画をハードウェアでデコードした結果は、CPU でデコードした結果と全フレームで一致しました。
- FDTP 1.23: H.264 と H.265 の 1920×1080・30fps の動画を、フレームの欠落なしで再生できることを確認しました（CPU 使用率は 4 コアの合計 400% のうち 5% 以下。縦向きの動画は約 150%）。再生中にサスペンドしても、復帰後に再生を続けられます。SD カードへの書き込みが続くと、映像が数秒止まることがあります。
- `rmp-jukebox` 1.7.0: SC-88Pro と Steinberg UR22C を接続し、サンプル曲「ページをめくれば」を動画と歌声つきで最後まで再生できることを確認しました。
- `pomera-stock` 1.0.4: 約 3 万字の文書の編集と保存、入力中の強制終了、変換しながらの速い入力（毎秒約 14 打）で、文書が壊れず、文字が抜けないことを確認しました。
- XFCE: 影と半透明の効果をオフにした設定で起動することを確認しました。
- `px68k-pomera` 2026.12.29: 1 フレームあたりの CPU 時間が、2026.12.21 と比べて約 33〜54% 短くなりました（超連射 68K と RC-System、16MHz と 33MHz）。表示の乱れがないこと、FD へ保存できること、終了後に画面が元に戻ることも確認しました。

### 確認していないこと

- `pomera-torne`: チューナーと USB オーディオ機器の抜き差し、1 時間以上の視聴、二か国語放送の副音声への切り替え、Debian 14 の実機での動作、受信を試した地域以外での受信、UR22C 以外の USB オーディオ機器での動作は、確認していません。
- `tenmaho2`〜`tenmaho6` の新しいバージョンは、最初から最後まで通しての動作確認はしていません。

### 既知の問題

- torne と USB オーディオ機器（Steinberg UR22C）を同じ USB ハブにつないで使った際、両方が同時に応答しなくなったことが 1 回あります。原因は調査中です。
- USB オーディオ機器の Steinberg UR22C が応答しなくなり、音が出なくなることがあります。以前のバージョンでも起きていて、原因は調査中です。DM250 をサスペンドして復帰させると、使えるようになったことがあります。

### 制限事項

- FDTP の動画再生では、映像だけを表示します。音声は出ません。10 ビットや HDR の動画、フラグメント形式の MP4 は開けません。
- FDTP の動画再生はコンソール用です。X（XFCE）で起動した FDTP からは開けません。
- Firefox などのブラウザの動画再生には、動画デコーダーは使われません。

### English

- **With a "torne", the digital TV tuner made for the PlayStation 3 in Japan, the DM250 can now show One-Seg broadcasts** (`pomera-torne` 1.0.0; Alt+t in the FDTP file list). The picture is One-Seg (320x180). Full-Seg and recording are not supported. You need the torne itself, a TV aerial cable and a USB hub with its own power supply. Checked on a DM250 with a test card (Debian 13): the driver loads by itself, 60 seconds were received without losing data, and a UR22C on the same hub played (silent) sound at the same time without delay. `pomera-torne` 1.0.0 showed the ten stations received there (2.5 to 4.3 seconds to the picture), found them by itself in about 3 minutes, collected their guide in about 5 minutes and went on by itself about 6 seconds after sleep. Not checked: unplugging the tuner or the sound interface, more than an hour of watching, the second language of a bilingual broadcast, other sound interfaces than the UR22C, and Debian 14 on the machine.
- The kernel now has drivers for circuits of the DM250's SoC (Rockchip RK3128) that were not used before: the H.264/MPEG-2/VP8/JPEG decoder (VPU), the H.265 decoder, the 2D accelerator (RGA), and more features of the display controller (VOP). The contiguous memory pool grew from 64MB to 96MB.
- **You do not need to write the image again for the kernel, FDTP 1.23, `pomera-stock` 1.0.4 and `px68k-pomera` 2026.12.29:** run `sudo apt update && sudo apt full-upgrade`, then reboot.
- **The new `rmp-jukebox` and `tenmaho2` to `tenmaho6` come only with this image** and are not updated by apt. The versions in your current image keep working after the kernel update.
- FDTP can now open videos (`.mp4`, `.mov`, `.m4v`; H.264 or H.265, 8 bit, up to 1920x1080) from its file list with v or Enter. Pictures only, no sound, and only on the console, not under X. HDR, 10-bit and fragmented files are not supported. The new kernel is required. It reads about 12 seconds ahead, but a video may still stop for a few seconds while the SD card is being written to for long. Keys can also be set to start a program of your choice (`bind KEY EXEC "command"` in `~/.fdtprc`); the list comes back when it ends.
- `rmp-jukebox` 1.7.0 now plays the videos in RMP songs (H.264 and H.265); the copy in earlier images could not play videos. The vocals of a song now go on when the video and lyrics screen is closed, `--wrd` starts with that screen, and a USB audio interface that stops responding is reopened while the song goes on. A sample song with H.265 video and vocals is in `/opt/rmp-jukebox/songs/`.
- FDTP and `px68k-pomera` now draw through the display controller instead of the GPU. The X68000 screen looks the same as before; a smooth scaling option was added (`X68OPTS="--scale smooth" x68 ch68`). The games skip redrawing when nothing changes; chapter 4 and parts of chapter 6 draw the background at 75% resolution and scale it up (text and windows stay at full resolution).
- A check image with the same packages as this one was written to an SD card and started on a DM250: the setup of the first start, Wi-Fi, a restart, a video in FDTP, the sample song, `px68k-pomera`, XFCE and `apt update` all worked.
- Checked on a DM250 with a test card (Debian 13) and the files of each package: updating to `pomera-kernel` 2026.12.29 and going back, hibernation, hardware decoding of 720p H.264 and H.265 with every frame identical to decoding on the CPU; FDTP 1.23 playing 1920x1080 30 fps videos without dropped frames (at most 5% of the 400% of the four cores, about 150% for upright videos), also across a suspend; `pomera-stock` 1.0.4 keeping documents intact and losing no letters at about 14 keys a second; `rmp-jukebox` playing the sample song to the end with its video and vocals. `px68k-pomera` 2026.12.29 used about 33 to 54% less CPU time per frame than 2026.12.21 (Cho Ren Sha 68K and RC-System, 16MHz and 33MHz), with no display glitches, and saved to floppy disk images.
- XFCE: window shadows and transparency are now off by default for new users (Settings Manager, Window Manager Tweaks, Compositor).
- Fixed: letters could get lost when typing fast in the stock editor (`pomera-stock` 1.0.4), above all when the same key was pressed twice quickly; the picture could be shown too low for a moment when the CPU wrote a large area of memory at once (`pomera-kernel` 2026.12.29); animated GIFs in FDTP advanced only once a second. In `px68k-pomera`, data written to a floppy disk was lost when the emulator was closed, and formatting a D88 image made it unusable.
- Known issue: a torne and the USB audio interface Steinberg UR22C on the same USB hub stopped responding together once. The cause is not known yet.
- Known issue: the USB audio interface Steinberg UR22C sometimes stops responding. This also happens with earlier versions. Suspending and resuming the DM250 has brought it back.
- Not verified: playing the new `tenmaho2` to `tenmaho6` from beginning to end. Web browsers do not use the video decoders.

## [2026.12.26] - 2026-12-26

**ポメラを RTP-MIDI（ネットワーク MIDI）の受信機として使えるようにしました。** iPhone・iPad・Mac で再生した曲を、ポメラに USB でつないだ MIDI 音源で鳴らせます。既定はオフで、オンにするまでポートは開きません。

### すでに使っている方へ

- **受信ツールは、イメージを書き込み直さなくても使えます。** 次のコマンドでインストールしてください。

  ```sh
  sudo apt update && sudo apt full-upgrade
  sudo apt install pomera-rtpmidi
  ```

- `rmp-jukebox` の新しい設定画面は、このイメージにだけ入っています（apt では更新されません）。

### 追加

- `pomera-rtpmidi` 1.0.0。`pomera-rtpmidi on` で受信を始め、`off` で停止します。オンにした時に接続しているネットワークだけで動きます。RTP-MIDI には暗号化も認証もないため、家庭内のネットワークだけで使ってください。使い方は README の「ネットワーク MIDI（RTP-MIDI）」にあります。
- `rmp-jukebox`: 設定画面（F5）に「ネットワークMIDI（RTP-MIDI）」を追加しました。LAN 内の RTP-MIDI 接続先へ送信する設定（既定はオフ）と、`pomera-rtpmidi` のオン・オフの切り替えができます。

### 変更

- 第3章から第6章のゲーム（`tenmaho3`〜`tenmaho6`）のデータファイルから、ゲームで使用しない制作時のメモを削除しました。ゲームの内容は変わりません。
- カーネルは 2026.12.25.2 と同じです。

### 実機で確認したこと（2026 年 12 月 26 日）

- Debian 13 の普段使いの SD カードに入れた `pomera-rtpmidi` で、iPhone の Retro MIDI Player Mobile から送った曲が、USB の MIDI インターフェースにつないだ音源で鳴ることを確認しました。オフにすると演奏が止まり、ポートが閉じることと、ポメラ本体のコンソールからパスワードなしで切り替えられることも確認しました。

### 確認していないこと

- このイメージそのものは、SD カードに書き込んで起動する確認をまだしていません。
- `rmp-jukebox` の新しい設定画面は、PC の Debian 13 で確認しました。ポメラの実機では、まだ確認していません。
- スリープやハイバネートのまま移動し、別の Wi-Fi につながった時に、受信が自動で止まるかは確認していません。外へ持ち出す時はオフにしてください。

### English

- Added `pomera-rtpmidi` 1.0.0, an RTP-MIDI (network MIDI) receiver: songs played on an iPhone, iPad or Mac are played by the USB MIDI sound modules connected to the Pomera. Off by default, with no ports open until you run `pomera-rtpmidi on`. RTP-MIDI has no encryption and no authentication: use it only on your home network.
- **You do not need to write the image again to use `pomera-rtpmidi`:** run `sudo apt update && sudo apt full-upgrade`, then `sudo apt install pomera-rtpmidi`.
- `rmp-jukebox`: the settings screen (F5) now has switches for sending to RTP-MIDI destinations on the LAN (off by default) and for `pomera-rtpmidi`. This part comes only with the image.
- Removed leftover production notes from the data files of `tenmaho3` to `tenmaho6`. The game content is unchanged. The kernel is the same as in 2026.12.25.2.
- Not verified: booting this exact image, the new settings screen of `rmp-jukebox` on the Pomera, and whether the receiver stops when a sleeping or hibernating Pomera wakes up on another Wi-Fi network.

## [2026.12.25.2] - 2026-12-25

**CPU を DM250 の純正の設定より低い電圧で動かしていたため、電圧の設定を修正したカーネル（`pomera-kernel` 2026.12.25）に更新しました。まれに固まる不具合の、有力な原因の候補です。** 再現性の低い不具合のため、原因の確定と解消の確認はまだできていません。

### すでに使っている方へ

- **イメージを書き込み直す必要はありません。** 次のコマンドで更新し、再起動してください。文書や設定はそのまま残ります。

  ```sh
  sudo apt update && sudo apt full-upgrade
  sudo reboot
  ```

- 更新の途中で DM250 が固まることがあります。10 分以上画面が変わらず、キー操作も受け付けない場合は、電源を強制的に切って入れ直してください。起動後に `sudo dpkg --configure -a` を実行し、もう一度 `sudo apt update && sudo apt full-upgrade` を実行してから再起動してください。

### 変更

- CPU の電圧を、純正の設定に 0.05 V を加えた値に変更しました（216〜816 MHz）。これまでは Linux カーネルに含まれる RK3128 の標準の設定をそのまま使っていて、純正より最大 0.1 V 低くなっていました。
- GPU の最高周波数を 480 MHz から 400 MHz に下げました。RK3128 のデータシートの上限を超えていたためです。純正の上限も 400 MHz です。
- メモリーなどにも供給される電源（`vdd_logic`）の電圧を、GPU が 200 MHz の時に 0.975 V から 1.050 V に上げました。
- 電圧の表とグラフ、変更の理由は、[pomera-kernel の変更履歴](https://github.com/yasoteien/pomera-kernel/blob/main/CHANGELOG.md)を参照してください。
- カーネル以外のパッケージは、2026.12.25.1 と同じです。

### 実機で確認したこと（2026 年 12 月 25 日）

- 2026.12.25.1 と同じ構成（更新前のカーネル）の確認用イメージで、起動、初回起動時の自動設定、Wi-Fi の接続、再起動を確認しました。
- 新しいカーネルは、Debian 13 の別の SD カードに入れて、起動、周波数ごとの電圧の設定、大きなパッケージのインストール、`tenmaho6` の起動と終了、再起動を確認しました。

### 確認していないこと

- このイメージそのものは、SD カードに書き込んで起動する確認をまだしていません。
- 初回起動時の、ユーザー名・パスワード・Wi-Fi を画面で入力する手順は、今回は実機で確認していません（手順は変えていません）。

### English

- Updated the kernel to `pomera-kernel` 2026.12.25, which fixes the CPU voltage settings. The CPU ran up to 0.1 V below the stock settings of the DM250, because we used the Linux defaults for the RK3128 as they are. This is a strong candidate for the cause of the rare freezes, but neither the cause nor the fix is confirmed yet. The new values are the stock settings plus 0.05 V (216 to 816 MHz).
- The maximum GPU frequency is now 400 MHz, the limit in the RK3128 datasheet and in the stock settings (it was 480 MHz). `vdd_logic` is now 1.050 V instead of 0.975 V when the GPU runs at 200 MHz.
- **You do not need to write the image again.** Run `sudo apt update && sudo apt full-upgrade` and reboot. If the DM250 freezes during the update, force the power off and on, run `sudo dpkg --configure -a`, update again and reboot.
- See the [pomera-kernel changelog](https://github.com/yasoteien/pomera-kernel/blob/main/CHANGELOG.en.md) for the table, the chart and the reasons. The other packages are the same as in 2026.12.25.1.
- Not verified: booting this exact image.

## [2026.12.25.1] - 2026-12-24

**おまけ（pomera-extras）に、「転生魔法少女は忙しい」第6章（RPG）を追加しました。**

### 追加

- `tenmaho6`（「転生魔法少女は忙しい」第6章、RPG の試作版）を追加しました。コンソール（X を起動していない状態）で `tenmaho6` を実行します。
  - ゲームパッド（Logicool F310 の D モード）での操作を前提にしていますが、キーボードでも遊べます。操作方法は BACK ボタンか H キーで開く「遊び方」で確認できます。
  - 起動後、曲や画像の読み込みが終わるまで 20 秒ほど「NOW LOADING」と表示されます。
  - 音は、USB オーディオ機器（動作を確認したのは Steinberg UR22C）から出ます。接続していない場合は、音なしで動きます。
  - 終了するには、START ボタンか Esc キーで一時停止して「第六章の入口へ戻る」を選び、入口の画面で「終わる」を選びます。
  - 第6章は、App Store で配信中の iPhone・iPad 版「転生魔法少女は忙しい」（バージョン 6.0.0 以降）でも遊べます。

### 変更

- `tenmaho6` が曲や画像のデータをメモリに固定できるように、`audio` グループのメモリロックの上限を 512MB に設定しました（`/etc/security/limits.d/91-pomera-memlock.conf`）。メモリに余裕がない時でも、音が途切れにくくなります。
- `tenmaho2`〜`tenmaho6` の実行ファイルとデータファイルから、制作用の注釈を取り除きました（ゲームの内容は変わりません）。
- カーネル（7.3.11）、FDTP、`pomera-stock`、`px68k-pomera` は 2026.12.24.1 と同じです。

### 2026.12.24.1 以前のバージョンを使っている方へ

- おまけはイメージにのみ収録しているため、第6章を遊ぶには新しいイメージを書き込む必要があります。書き込むと SD カードの内容はすべて消えるので、事前にホームディレクトリの文書・設定・セーブデータなどをバックアップしてください。
- 第6章を遊ばない場合は、書き込み直す必要はありません。カーネルやほかのパッケージは `sudo apt update && sudo apt full-upgrade` で更新できます。

### 実機で確認したこと

確認用のイメージを SD カードに書き込み、DM250 の実機で次の動作を確認しました（2026 年 12 月 24 日。制作用の注釈を取り除く前のもので、そのほかの材料は同じです）。

- 起動と、初回起動時の自動設定（内蔵メモリ・純正辞書・純正エディタ）
- 再起動、Wi-Fi の接続、XFCE の起動と終了
- 純正エディタ（`pomera`）と、`tenmaho2`〜`tenmaho6` の起動

### 確認していないこと

- 制作用の注釈を取り除いた後のイメージは、実機での起動をまだ確認していません。
- 初回起動時の、ユーザー名・パスワード・Wi-Fi を画面で入力する手順は、このバージョンでは実機で確認していません（手順は 2026.12.24.1 から変えていません）。

### 問題があった場合

- 純正エディタを自動で設定できなかった場合は、ログインしてから `sudo pomera-stock-setup` を実行してください。そのほかの問題があった場合は、[Issues](https://github.com/yasoteien/pomera-dm250-image/issues) でお知らせください。

### English

- Added `tenmaho6` to the extras: chapter 6 of "Tensei Mahou Shoujo wa Isogashii" (an RPG prototype). Run `tenmaho6` on the console (not under X). It is designed for a gamepad (Logitech F310, sold as Logicool F310 in Japan, in D mode); a keyboard also works. Press BACK or H for help. "NOW LOADING" is shown for about 20 seconds after the start while the music and images are read. To quit, pause with START or Esc, return to the chapter entrance and choose "終わる". Chapter 6 is also in the iPhone/iPad version on the App Store (version 6.0.0 or later).
- The `audio` group may now lock up to 512 MB of memory, so that the game can keep its music and images in memory.
- The kernel (Linux 7.3.11), FDTP, `pomera-stock` and `px68k-pomera` are the same as in 2026.12.24.1. The extras are only in the image; writing a new image replaces everything on the SD card, so back up your home directory first.
- Leftover development comments were removed from the executables and data files of `tenmaho2` to `tenmaho6`. The games themselves are unchanged.
- Checked on a DM250 with a test image made before the comments were removed (the other materials are the same): booting, the automatic setup at the first boot, rebooting, Wi-Fi, XFCE, the stock editor and starting `tenmaho2` to `tenmaho6`.
- Not verified on the machine: booting this exact image, and typing the user name, password and Wi-Fi settings at the first boot (unchanged since 2026.12.24.1).
- If the stock editor was not set up, run `sudo pomera-stock-setup` after logging in. If you have another problem, please open an [issue](https://github.com/yasoteien/pomera-dm250-image/issues).

## [2026.12.24.1] - 2026-12-24

**今後、純正ファームウェアの新しいバージョンが公開されても、純正エディタの初回設定がなるべく止まらないようにした版です。** 2026.12.24 で純正エディタを使えている方は、更新を急ぐ必要はありません。

### 変更

- `pomera-stock` を 1.0.3 に更新しました。純正 OS のシステムファイルが確認済みのものと違っていても、注意を表示したうえで設定を続けます。純正エディタそのものが確認済みのものと違う場合や、必要なライブラリが足りない場合は中止します。
- カーネルやほかのパッケージは、2026.12.24 と同じです。

### 2026.12.24 以前のバージョンを使っている方へ

- イメージを書き込み直す必要はありません。次のコマンドで更新できます。

```
sudo apt update
sudo apt full-upgrade
```

### 確認していないこと

- このイメージを SD カードに書き込み、初回起動時の自動設定が完了するかどうかは、実機では確認していません。自動で設定できなかった場合は、ログインしてから `sudo pomera-stock-setup` を実行してください。

### English

- `pomera-stock` 1.0.3: when a later stock firmware changes the stock OS root file system, the setup now shows a note and goes on instead of stopping. It still stops when the stock editor itself is a different build or a library it needs is missing.
- The kernel and the other packages are the same as in 2026.12.24. No need to rewrite the card: `sudo apt update && sudo apt full-upgrade`. If the editor already works, there is no hurry to update.
- Not verified on the machine: the automatic setup at the first boot from this image. If it did not work, run `sudo pomera-stock-setup` after logging in.

## [2026.12.24] - 2026-12-24

**ポメラの純正ファームウェアのバージョンが Ver.1.1.0.0 以外の場合に、純正エディタを使えない不具合を修正しました。** Ver.1.2.0.0、1.3.0.0、1.4.0.0 と、一度もアップデートしていない本体でも、純正エディタと ATOK を Debian のコンソールから使えるようになります。

### 修正

- `pomera-stock` を 1.0.2 に更新しました。1.0.1 では、純正ファームウェアが Ver.1.1.0.0 以外の本体で `sudo pomera-stock-setup` が中止され、初回起動時の自動設定もできませんでした。キングジムのアップデートを適用すると、純正 OS のシステムファイル（ライブラリやコマンドなど）の中身が変わります。1.0.1 には、照合用のハッシュ値として、Ver.1.1.0.0 のものしか登録していませんでした。

### 変更

- Linux カーネルを 7.3.11 に更新しました（pomera-kernel 2026.12.23）。

### 2026.12.23.1 以前のバージョンを使っている方へ

- イメージを書き込み直す必要はありません。次のコマンドで更新できます。

```
sudo apt update
sudo apt full-upgrade
sudo apt install pomera-stock
```

- 純正エディタをまだ設定できていない場合は、続けて次のコマンドを 1 回だけ実行してください。5 分ほどかかります。

```
sudo pomera-stock-setup
```

### 確認した範囲

- 純正エディタの動作は、Debian 13 版で、純正ファームウェアが Ver.1.1.0.0 の本体 1 台を使って確認しました。Ver.1.4.0.0（システムファイルは Ver.1.3.0.0 と同じ内容）は、この本体でシステムファイルだけを差し替えて確認しました。Ver.1.2.0.0 と、一度もアップデートしていない本体のシステムファイルは、PC 上のテスト環境だけで確認しています。
- このイメージを SD カードに書き込み、初回起動時の自動設定が完了するかどうかは、実機では確認していません。自動で設定できなかった場合は、ログインしてから `sudo pomera-stock-setup` を実行してください。

### English

- `pomera-stock` 1.0.2: the setup of the stock editor stopped on every DM250 whose stock software was not Ver. 1.1.0.0. It now also accepts Ver. 1.2.0.0, 1.3.0.0 and 1.4.0.0, and units that have never been updated. Checked on one DM250 with Ver. 1.1.0.0, and on the same unit with the stock OS root file system of 1.4.0.0 (the same as 1.3.0.0); the others only in a test environment on a PC.
- Linux kernel 7.3.11 (pomera-kernel 2026.12.23).
- No need to rewrite the card: `sudo apt update && sudo apt full-upgrade && sudo apt install pomera-stock && sudo pomera-stock-setup`.
- Not verified on the machine: the automatic setup at the first boot from this image. If it did not work, run `sudo pomera-stock-setup` after logging in.

## [2026.12.23.1] - 2026-12-23

**ポメラ本体の純正エディタと ATOK を、Debian のコンソールから使えるようになりました。** 初回起動の時に自動で設定されるので、ログインして `pomera` と入力すると純正エディタが開きます。

### 追加

- `pomera-stock` 1.0.1 を追加しました。`pomera` で純正エディタを開き、Alt+Esc で Debian に戻ります。純正のファイルはイメージに含まれておらず、初回起動の時に、お使いの本体の内蔵メモリから読み取ります。そのため、初回起動の設定にかかる時間が 5 分ほど長くなりました。

### 変更

- FDTP を 1.22 に更新しました。Alt+e で文書を純正エディタで開けます。Ctrl+e の外部エディタは、装丁本モードからも使えます。

### 2026.12.23 以前のバージョンを使っている方へ

- イメージを書き込み直す必要はありません。次のコマンドで同じ機能を追加できます。`sudo pomera-stock-setup` は最初に 1 回だけ実行します（5 分ほど）。

```
sudo apt update
sudo apt full-upgrade
sudo apt install pomera-stock
sudo pomera-stock-setup
```

### 確認していないこと

- このイメージを SD カードに書き込み、初回起動時の自動設定が完了することは、実機では確認していません。自動で設定できなかった場合は、ログインしてから `sudo pomera-stock-setup` を実行してください。

### English

- Added `pomera-stock` 1.0.1: `pomera` on the console opens the DM250's own editor with ATOK, and `Alt+Esc` returns to Debian. No stock files are in the image; they are read from your own unit at the first boot, which now takes about 5 minutes longer.
- FDTP 1.22: `Alt+e` opens a document in the stock editor.
- No need to rewrite the card: `sudo apt update && sudo apt full-upgrade && sudo apt install pomera-stock && sudo pomera-stock-setup` adds the same to earlier images.
- Not verified on the machine: the automatic setup at the first boot from this image. If it did not work, run `sudo pomera-stock-setup` after logging in.

## [2026.12.23] - 2026-12-23

**Linux 7.3 系が LTS（長期サポート）になった区切りのリリースです。** おまけ（pomera-extras）には、「転生魔法少女は忙しい」第5章（2D 対戦格闘）と、第4章のエンディングの動画を追加しました。

収録している Linux 7.3 系カーネルは、kernel.org で longterm（LTS、長期サポート）に指定されました。サポートは 2028 年 10 月まで続く予定です（2026 年 12 月 23 日時点、[kernel.org のリリース一覧](https://www.kernel.org/category/releases.html)）。カーネル（7.3.10）、FDTP、`px68k-pomera` は 2026.12.22 版と同じです。

### 追加

- `tenmaho5`（転生魔法少女は忙しい 第5章、2D 対戦格闘の試作版）を追加しました。コンソール（X を起動していない状態）で `tenmaho5` を実行します。ゲームパッド（Logicool F310 の D モード）での操作を前提にしていますが、キーボードでも遊べます。操作は BACK ボタンか H キーで開く「遊び方」で確認できます。終了するには、タイトル画面で「終わる」を選びます。

### 変更

- `tenmaho4`（第4章）にエンディングの動画を追加し、台詞を iOS 版 5.0.0 に合わせました。

### 2026.12.22 以前のバージョンを使っている方へ

- おまけはイメージにのみ収録しているため、利用するには新しいイメージを書き込む必要があります。書き込むと SD カードの内容はすべて置き換わるので、事前にホームディレクトリの文書・設定・セーブデータなどをバックアップしてください。
- カーネルと FDTP は、イメージを書き込み直さなくても `sudo apt update && sudo apt full-upgrade` のあとに再起動すると更新できます。2026.12.20 以前のバージョンから更新する場合は、下の 2026.12.22 の「2026.12.20 以前のバージョンを使っている方へ」もお読みください。

### English

- This release marks Linux 7.3 becoming a longterm (LTS) series.
- Added `tenmaho5` to the extras: chapter 5 of "Tensei Mahou Shoujo wa Isogashii" (a 2D fighting game prototype). Run `tenmaho5` on the console (not under X). It is designed for a gamepad (Logitech F310, sold as Logicool F310 in Japan, in D mode); a keyboard also works. Press BACK or H for help, and quit from the title screen.
- `tenmaho4` (chapter 4) now has an ending movie, and its dialogue follows version 5.0.0 for iOS.
- The kernel (Linux 7.3.10), FDTP and `px68k-pomera` are the same as in 2026.12.22. Linux 7.3 is now a longterm (LTS) release on kernel.org, with a projected EOL of October 2028. The extras are only in the image; writing a new image replaces everything on the SD card, so back up your home directory first.

## [2026.12.22] - 2026-12-22

**SD カードから読み込んだデータが、エラー表示なしに壊れることがある不具合を修正したカーネルを収録しました。** 2026.12.20 以前のバージョンを使っている方は、下の「2026.12.20 以前のバージョンを使っている方へ」の手順で更新してください。

### 変更

- カーネルを pomera-kernel 2026.12.22（Linux 7.3.10、`pomera-kernel-tools` 0.13）に更新しました。SD カードから一度に大量のデータを読み込むとデータが壊れることがある不具合（Linux カーネルのバグ）を修正し、SD カードの読み書きエラーをカーネルログに記録するようにしました。
- FDTP を 1.21 に更新しました。原稿を音声で確認できる読み上げ機能を追加しています。読み上げに必要なパッケージ（`open-jtalk`、`open-jtalk-mecab-naist-jdic`）も最初から入っています。
- `px68k-pomera` を 2026.12.21 に更新しました。
- `pomera-extras` は 2026.12.17 版から変更ありません。

### 2026.12.20 以前のバージョンを使っている方へ

- イメージを書き込み直さなくても、`sudo apt update && sudo apt full-upgrade` のあとに再起動すると、カーネル、FDTP、`px68k-pomera` を更新できます。読み上げに必要なパッケージも一緒に入ります。
- 更新作業中はまだ更新前のカーネルが動作しており、途中で DM250 が応答しなくなることがあります。今回修正した不具合が原因の可能性がありますが、まだ特定できていません。10 分以上画面が変わらず、キー操作も受け付けない場合は、電源を強制的に切って入れ直してください。その場合は、起動後に `sudo dpkg --configure -a` を実行し、もう一度 `sudo apt full-upgrade` を実行し、完了後に再起動してください。

### English

- Kernel: pomera-kernel 2026.12.22 (Linux 7.3.10, `pomera-kernel-tools` 0.13). It fixes a Linux kernel bug that could silently corrupt data in large reads from the SD card, and logs SD card errors.
- FDTP 1.21: reads manuscripts aloud for proofreading. The packages it needs (`open-jtalk`, `open-jtalk-mecab-naist-jdic`) are included.
- `px68k-pomera` 2026.12.21. `pomera-extras` is unchanged from 2026.12.17.
- On 2026.12.20 or earlier, `sudo apt update && sudo apt full-upgrade` and a reboot update the kernel and FDTP without rewriting the image. The old kernel is still running during the upgrade, and the DM250 may stop responding; the bug fixed here may be the cause, but this is not confirmed. If it stalls for more than 10 minutes, force the power off and turn it back on, run `sudo dpkg --configure -a`, and then run `sudo apt full-upgrade` again.

## [2026.12.20] - 2026-12-20

**カーネルを Linux 7.3.10 に更新したリリースです。** あわせて FDTP を 1.20 に更新しました。おまけ（`pomera-extras`・`px68k-pomera`）は 2026.12.17 版と同じです。

### 変更

- カーネルを pomera-kernel 2026.12.20（Linux 7.3.10、`pomera-kernel-tools` 0.13）に更新しました。SD カード・Wi-Fi・Bluetooth の不具合を修正しています。
- FDTP を 1.20 に更新しました。原稿を縦書きで読める装丁本モード、Word（.docx）への書き出し、ポメラの日記を本の形で読む機能を追加しました。

### 2026.12.17 以前の版を使っている人へ

- カーネルと FDTP は、イメージを書き込み直さなくても `sudo apt update && sudo apt full-upgrade` で更新できます。
- Linux 7.3.9 からの更新で、カーネルパッケージの展開中に SD カードが応答しなくなり、更新が止まることがあります。10 分以上進まない場合は、電源を強制的に切って入れ直し、`sudo dpkg --configure -a` のあとに、もう一度 `sudo apt full-upgrade` を実行してください。このイメージには最初から Linux 7.3.10 が入っているので、書き込んだ後の最初の更新で 7.3.9 からカーネルを更新することはありません。原因は調査中です。

### English

- Kernel: pomera-kernel 2026.12.20 (Linux 7.3.10, `pomera-kernel-tools` 0.13), with fixes for the SD card, Wi-Fi and Bluetooth.
- FDTP 1.20: book mode, Word (.docx) export, and reading the Pomera diary as a book.
- The extras (`pomera-extras`, `px68k-pomera`) are unchanged from 2026.12.17.
- On 2026.12.17 or earlier, `sudo apt update && sudo apt full-upgrade` updates the kernel and FDTP without rewriting the image. When upgrading from Linux 7.3.9, the upgrade may hang while the kernel package is being unpacked. If it stalls for more than 10 minutes, force the power off and turn it back on, run `sudo dpkg --configure -a`, and then run `sudo apt full-upgrade` again. This image ships with Linux 7.3.10, so its first upgrade does not update the kernel from 7.3.9. The cause is under investigation.

## [2026.12.17] - 2026-12-17

**おまけ（pomera-extras）に「転生魔法少女は忙しい」第4章（ローグライク）を追加したリリースです。** あわせて、カーネル（7.3.9）、FDTP（1.19）、おまけの rmp-jukebox・tenmaho2・tenmaho3 を更新しました。

### 追加

- おまけ（pomera-extras）に `tenmaho4`（転生魔法少女は忙しい 第4章、ローグライクの試作版）を追加しました。コンソール（X を起動していない状態）で `tenmaho4` を実行します。キーボードだけで遊べます。操作は H キーで開くヘルプで確認できます。終了するには、Esc キーで一時停止メニューを開き、「終わる」を選びます。

### 変更

- カーネルを pomera-kernel 2026.12.15.1（Linux 7.3.9、`pomera-kernel-tools` 0.13）に更新しました。
- FDTP を 1.19 に更新しました。
- `tenmaho2`・`tenmaho3`（おまけ）: 曲と効果音を Ogg Vorbis 形式に変換しました。SD カードからの読み込み量が減り、初回の読み込みが速くなります。曲の読み込みが終わるまで「NOW LOADING」を表示し、終わってから場面を始めます。
- `rmp-jukebox`（おまけ）: CPU の割り当てと優先度を見直し、曲と WRD・SRY の画像の読み込みを、画面の描画とは別のスレッドで行うようにしました。終了時に MIDI の送信完了を待つ時間に上限を設けました。

### 修正

- `tenmaho2`・`tenmaho3`（おまけ）: 32 ビット環境で WAV ファイルの末尾を読み込む際に、位置の計算がオーバーフローする不具合を修正しました。

### 2026.12.13 以前のバージョンを使っている人へ

- カーネルと FDTP は、イメージを書き込み直さなくても `sudo apt update && sudo apt full-upgrade` で更新されます。
- おまけ（`tenmaho4` の追加、`rmp-jukebox`・`tenmaho2`・`tenmaho3` の更新）はイメージにだけ収録しているので、新しいイメージを書き込むとインストールされます。書き込むと SD カードの中身はすべて置き換わるので、事前にホームディレクトリの文書・設定・セーブデータなどをバックアップしてください。

### English

- Added `tenmaho4` to the extras: chapter 4 of "Tensei Mahou Shoujo wa Isogashii" (a roguelike prototype). Run `tenmaho4` on the console (not under X). Keyboard only; press H for help, and quit from the pause menu (Esc).
- Kernel: pomera-kernel 2026.12.15.1 (Linux 7.3.9, `pomera-kernel-tools` 0.13). FDTP 1.19.
- Extras: `tenmaho2` and `tenmaho3` use Ogg Vorbis for music and sound effects and load faster; `rmp-jukebox` moves song and WRD/SRY image loading off the drawing thread. Fixed an overflow when reading the end of a WAV file on 32-bit systems.
- On 2026.12.13 or earlier, `sudo apt update && sudo apt full-upgrade` updates the kernel and FDTP; the extras come only with a new image.

## [2026.12.13] - 2026-12-13

**X68000 エミュレータ px68k-pomera を収録したリリースです。** カーネル（7.3.8）、FDTP、おまけは 2026.12.12.1 版と同じです。

### 追加

- X68000 エミュレータ [px68k-pomera](https://github.com/yasoteien/px68k-pomera) 2026.12.13.1 を収録しました。テキストコンソール（X を起動していない状態）で `x68` を実行すると Human68k が起動します。Human68k 以外の X68000 用ソフトは収録していません。`x68-get list` でダウンロードできるソフトの一覧を表示し、`x68-get <名前>` で配布元からダウンロードします。
- 使い方は README の「X68000 エミュレータ（px68k-pomera）」と `/usr/share/doc/px68k-pomera/README.md` を参照してください。

### 変更

- CPU の周波数を調整する方式（cpufreq の governor）を、ondemand から schedutil に変更しました。ondemand では、px68k-pomera の実行中に周波数が低いまま上がらず、音が途切れる事がありました。schedutil でも、負荷が低い時は今までどおり周波数が下がります。設定は `/etc/tmpfiles.d/pomera-cpufreq.conf` にあります。元に戻す場合は、このファイルの `schedutil` を `ondemand` に書き換えてから再起動してください。

### 2026.12.12.x 版を使っている人へ

- イメージを書き込み直さなくても、次のコマンドでインストールできます。

```
sudo apt update && sudo apt install px68k-pomera
```

- px68k-pomera は、音声と MIDI のスレッドをリアルタイム優先度で動かします。2026.12.12 版（2026.12.12.1 版より前）を使っている場合は、次のコマンドでリアルタイム優先度の設定を追加してから再起動してください（2026.12.12.1 版以降は設定済みです）。

```
echo '@audio - rtprio 50' | sudo tee /etc/security/limits.d/90-pomera-rtprio.conf
```

- CPU の周波数を調整する方式を schedutil に切り替えるには、次のコマンドを実行します（すぐに切り替わり、再起動後も維持されます）。元に戻す場合は、`/etc/tmpfiles.d/pomera-cpufreq.conf` の `schedutil` を `ondemand` に書き換えてから再起動してください。

```
echo 'w /sys/devices/system/cpu/cpufreq/policy0/scaling_governor - - - - schedutil' | sudo tee /etc/tmpfiles.d/pomera-cpufreq.conf
sudo systemd-tmpfiles --create /etc/tmpfiles.d/pomera-cpufreq.conf
```

### English

- Added the X68000 emulator [px68k-pomera](https://github.com/yasoteien/px68k-pomera) 2026.12.13.1. Run `x68` on the console to start Human68k. No X68000 software is included; `x68-get list` shows what can be downloaded from the original distribution sites.
- On 2026.12.12.x, install it without rewriting the card: `sudo apt update && sudo apt install px68k-pomera`.
- On 2026.12.12 (before 2026.12.12.1), add the real-time priority setting and reboot: `echo '@audio - rtprio 50' | sudo tee /etc/security/limits.d/90-pomera-rtprio.conf`.
- The CPU frequency governor is now schedutil instead of ondemand (`/etc/tmpfiles.d/pomera-cpufreq.conf`); with ondemand the frequency stayed low while the emulator ran and the sound broke up. On 2026.12.12.x, use the two commands above to switch.

## [2026.12.12.1] - 2026-12-12

**2026.12.12 版の不具合を修正したリリースです。** カーネル（7.3.8）、FDTP、おまけは 2026.12.12 版と同じです。

### 修正

- 無変換キーを単独で押しても、何も入力されない不具合を修正しました。単独で押した時は無変換キーとして動作し、ほかのキーと組み合わせた時は PageUp・Home などになります。
- SD カードの FAT パーティションのマウントポイント（`/mnt/sd`）がなく、`sudo mount /mnt/sd` が失敗する不具合を修正しました。
- GPU がサスペンドするまでの時間を 0.2 秒から 15 分に変更しました。FDTP の応答が止まるのを防ぎ、システム情報（Alt+i）の黄色の通知も出なくなります。
- `rmp-jukebox`（おまけ）が MIDI の送信を高い優先度で行えるようにしました（audio グループにリアルタイム優先度を許可）。負荷がかかっても送信が遅れにくくなります。
- 無変換キーの修正を含む pomera-kernel 2026.12.12.1（`pomera-kernel-tools` 0.11）を最初から収録しています。

### 2026.12.12 版を使っている人へ

- 再書き込みは必須ではありません。無変換キーの不具合は `sudo apt update && sudo apt upgrade` で修正されます。`/mnt/sd` は `sudo mkdir -p /mnt/sd` で作成できます。
- GPU と `rmp-jukebox` の優先度の設定は、イメージを書き込み直すと適用されます（事前にホームディレクトリの文書をバックアップしてください）。書き込み直さずに設定する場合は、次のコマンドを実行してから再起動してください（1 行目が GPU、2 行目が `rmp-jukebox` の優先度）。

```
echo 'ACTION=="bind", SUBSYSTEM=="platform", KERNEL=="10090000.gpu", ATTR{power/autosuspend_delay_ms}="900000"' | sudo tee /etc/udev/rules.d/91-pomera-gpu.rules
echo '@audio - rtprio 50' | sudo tee /etc/security/limits.d/90-pomera-rtprio.conf
```

両方の設定を元に戻す場合は、次のコマンドを実行してから再起動してください（片方だけ戻す場合は、そのファイルだけを削除します）。

```
sudo rm /etc/udev/rules.d/91-pomera-gpu.rules /etc/security/limits.d/90-pomera-rtprio.conf
```

### English

- Fixed: Muhenkan alone typed nothing; it now types Muhenkan, and with other keys it still gives PageUp, Home and so on.
- Fixed: the mount point `/mnt/sd` for the FAT partition was missing, so `sudo mount /mnt/sd` failed.
- The GPU now waits 15 minutes instead of 0.2 seconds before it suspends, which keeps FDTP from stalling.
- rmp-jukebox (extras) may send MIDI at a real-time priority (rtprio for the audio group).
- pomera-kernel 2026.12.12.1 (`pomera-kernel-tools` 0.11) is installed from the start. The kernel (7.3.8), FDTP and the extras are the same as in 2026.12.12.
- Users of 2026.12.12 do not need to rewrite the card: the Muhenkan fix comes with `sudo apt update && sudo apt upgrade`, and `sudo mkdir -p /mnt/sd` makes the mount point. The GPU setting and the rmp-jukebox priority come with the new image; to set them without rewriting, run the commands below and reboot (line 1: GPU, line 2: rmp-jukebox priority). To undo, delete the two files and reboot.

```
echo 'ACTION=="bind", SUBSYSTEM=="platform", KERNEL=="10090000.gpu", ATTR{power/autosuspend_delay_ms}="900000"' | sudo tee /etc/udev/rules.d/91-pomera-gpu.rules
echo '@audio - rtprio 50' | sudo tee /etc/security/limits.d/90-pomera-rtprio.conf
```

## [2026.12.12] - 2026-12-12

**Linux 7.3 へ移行し、おまけ（MIDI プレーヤーとゲーム）を追加したリリースです。** 実機で見つけた日本語入力などの不具合も修正しました。

### 変更

- **カーネルを Linux 7.3.8（pomera-kernel 2026.12.12）にしました。** 7.3 は次の LTS（長期サポート）になる予定の系統です。6.18 のイメージを使っている場合も、`sudo apt update && sudo apt upgrade` で 7.3 へ更新されます。
- **おまけを 3 つ追加しました**（`/opt` に置き、apt リポジトリには無く、この SD イメージにだけ入っています）:
  - `rmp-jukebox`: Retro MIDI Player の Pomera 版。USB でつないだ外部の MIDI 音源で、MIDI・RCP などの曲を再生します。コンソールでも X でも動き、X ではメニューの「マルチメディア」から起動できます。
  - `tenmaho2`・`tenmaho3`: 「転生魔法少女は忙しい」の第2章（横スクロールのシューティング）・第3章（麻雀）の試作版。コンソールで動きます（X の上では動きません）。
- XFCE のパネルに電池の表示（電源管理）を追加しました（右上）。

### 修正

- **X（XFCE）で日本語を入力できない不具合を修正しました。** ibus を X のアプリと連携させるパッケージ（ibus-gtk3・im-config）が入っていなかったためです。**X とコンソールのどちらも、半角/全角と Ctrl+Space で日本語入力を切り替えられます。**
- コンソール（fbterm）で、半角/全角キーで日本語入力を切り替えられない不具合を修正しました。
- XFCE を起動すると、電源状態を管理するサービス（upower）を起動できない不具合を修正しました。
- 一般ユーザーで `ping` を実行できない不具合を修正しました。また、iPhone の USB テザリングに必要なパッケージ（usbmuxd）が入っていなかったので追加しました。
- 初回起動で作るユーザーを、render・lp・systemd-journal グループにも追加するようにしました。render グループに入っていないと、ssh から起動した GPU を使うプログラムがソフトウェアレンダリングになり、動作が遅くなります。

### 公開後の修正

- **無変換キーを単独で押しても、何も入力されない不具合がありました。** 2026-12-12 に公開した pomera-kernel 2026.12.12.1（`pomera-kernel-tools` 0.11）で直ります。`sudo apt update && sudo apt upgrade` を実行すると、単独で押した時は無変換キーとして動作し、ほかのキーと組み合わせた時は PageUp・Home などになります（`/etc/keyd/pomera.conf` を自分で変えている場合は書き換えません）。次のバージョンのイメージでは、最初から修正済みです。

### 前のバージョン（2026.11.23・2026.11.28）を使っている人へ

- **このバージョンでの再書き込みを推奨します**（再書き込みする前に、ホームディレクトリの文書のバックアップを取ってください）。
- 再書き込みしなくても、カーネルは `sudo apt update && sudo apt upgrade` で 7.3 へ更新され、上の「修正」は次のコマンドで適用できます（おまけはイメージだけなので入りません）:
  `sudo apt update && sudo apt install pomera-image-fixes`
  Mozc の切替キー（Ctrl+Space）は、次のログインの時に自動で追加されます（Mozc のキー設定を自分で変えている場合は追加しません）。
  render・lp・systemd-journal グループへの追加は自動では行われません。必要な場合は `sudo usermod -aG render,lp,systemd-journal $USER` を実行し、一度ログアウトしてログインし直す（または再起動する）と反映されます。

### English

- **Kernel Linux 7.3.8** (pomera-kernel 2026.12.12; 7.3 is expected to be the next LTS). Users of the 6.18 images move to 7.3 with `sudo apt update && sudo apt upgrade`.
- **Extras** (in `/opt`, only in this image, not in the apt repository): `rmp-jukebox` (Retro MIDI Player for the Pomera; plays MIDI/RCP songs on an external USB MIDI module; console or X, in the XFCE menu under Multimedia), and `tenmaho2`/`tenmaho3` (prototype games, console only).
- XFCE panel: battery indicator.
- The user made on the first boot is now also in the render, lp and systemd-journal groups (without render, GPU programs started over ssh fall back to software rendering). Users of earlier images can add them with `sudo usermod -aG render,lp,systemd-journal $USER`, then log out and back in (or reboot).
- Fixed: Japanese input in X (ibus-gtk3 and im-config were missing); Hankaku/Zenkaku in the console; upower failing in XFCE; `ping` for normal users; usbmuxd for iPhone USB tethering. Both Hankaku/Zenkaku and Ctrl+Space toggle Japanese input in X and in the console.
- Fixed after release: pressing the Muhenkan key alone typed nothing. pomera-kernel 2026.12.12.1 (`pomera-kernel-tools` 0.11) fixes it with `sudo apt update && sudo apt upgrade`; Muhenkan alone then types Muhenkan, and with other keys it still gives PageUp, Home and so on. The next image has it from the start.
- Users of 2026.11.23/2026.11.28: rewriting the card with this image is recommended. Without rewriting, the kernel updates via apt and the fixes install with `sudo apt update && sudo apt install pomera-image-fixes` (the extras are image-only).

## [2026.11.28] - 2026-11-28

**お詫びと修正のリリースです。** 2026.11.23 版には、次の不具合がありました。ご迷惑をおかけし、申し訳ありません。

### 修正

- **XFCE を起動できない不具合を修正しました。** `startx` が「Cannot run in framebuffer mode」で止まっていました。DM250 には画面用（rockchip-drm）と GPU 用（lima）の 2 つの DRM があり、X の設定で画面の方を指していなかったためです。`/etc/X11/xorg.conf.d/20-pomera-modesetting.conf` に `Option "kmsdev" "/dev/dri/card0"` を追加しました。
- **XFCE でのログイン時の通知ウィンドウが文字化けして読めない不具合を修正しました。** ウィンドウ（xmessage）は日本語を表示できないため、英語で出すようにしました（端末での通知は今までどおり日本語）。
- ログインのたびに fluidsynth を起動できず、journal に失敗が記録される不具合を修正しました（`fluidsynth.service` のユーザーユニットを mask。音には関係しません）。

### 変更

- **普段の swap を、SD カードからメモリを圧縮する zram（384MB、lzo-rle）に変えました。** SD カードへの swap は極端に遅く、メモリが足りなくなると本体が固まる事がありました。zram では、メモリが足りなくなっても動きが大きくは落ちません。それでも足りない時は、固まる代わりにアプリが閉じられます。
- SD カードの末尾の swap（1GiB）は、hibernate のイメージを書く時だけ使うようにしました（普段は使いません）。
- カーネルを 6.18.65（pomera-kernel 2026.11.24.1）にしました。

### 2026.11.23 版を使っている人へ

- 再書き込みしなくても、X だけなら次の 1 行で直ります（端末で実行してから `startx`）:
  `printf 'Section "Device"\n\tIdentifier "pomera-drm"\n\tDriver "modesetting"\n\tOption "kmsdev" "/dev/dri/card0"\nEndSection\n' | sudo tee /etc/X11/xorg.conf.d/20-pomera-modesetting.conf`
- zram などほかの変更は、このバージョンで再書き込みすると入ります。

### English

- **Apology and fix release.** The 2026.11.23 image had bugs. We are sorry for the trouble.
- Fixed: **XFCE did not start** (`startx` stopped with "Cannot run in framebuffer mode"). The X config now points at the display DRM device (`Option "kmsdev" "/dev/dri/card0"`). Users of 2026.11.23 can apply the same one-line fix shown above without rewriting the card.
- Fixed: the login notice window in XFCE showed garbled text (xmessage cannot show Japanese); it is now in English. Stopped the failing per-user `fluidsynth.service` at login.
- Changed: **the everyday swap is now a 384 MB compressed-memory zram (lzo-rle)** instead of the SD card, which was very slow and could freeze the machine under memory pressure. The 1 GiB swap at the end of the card is now used only for the hibernation image.
- Kernel 6.18.65 (pomera-kernel 2026.11.24.1).

## [2026.11.23] - 2026-11-23

最初の公開です。**8GB 以上の SD カードが必要です。** 書き込み方法・初回起動・検証方法は README を見てください。

### 中身

- Debian 13（trixie、armhf）。日本語の表示と入力（ja_JP.UTF-8・日本語のフォント・Mozc・DM250 の JIS 配列）、XFCE。
- 独自にビルドした Linux カーネル 6.18.64 と U-Boot（yasoteien/pomera-kernel）。以後の更新は `sudo apt update && sudo apt full-upgrade` で入ります。
- FDTP 1.18（おすすめの設定を適用した状態）。
- 初回起動で、ユーザー名・パスワード・Wi-Fi を聞きます（共通のパスワードはありません）。`/` パーティションを SD カードいっぱいまで拡張し、swap 1GiB を作ります。
- 日本版 DM250 では、本体の内蔵メモリを読み取り専用で見られるようにし、純正の辞書と ATOK の固有名詞を Mozc に取り込みます（自動）。
- ssh は既定で無効です（`pomera-ssh on` で有効にする）。自動更新はせず、ログインの時にセキュリティ更新の件数を通知します。

### 既知の問題・注意事項

- Wi-Fi は nmtui で設定します（Tab と矢印キーで動きます）。DM250 の Wi-Fi は 2.4GHz だけです。

### English

- First release. **Requires a microSD card of 8 GB or larger.** See README.en.md for writing, first boot, and verification.
- Debian 13 (trixie, armhf) with Japanese display and input, XFCE, a self-built Linux 6.18.64 kernel and U-Boot (updated via apt from yasoteien/pomera-kernel), and FDTP 1.18 with the recommended settings.
- The first boot asks for a user name, password, and Wi-Fi (no shared default password), grows `/` to fill the card, and makes a 1 GiB swap.
- ssh is off by default (`pomera-ssh on`). No automatic updates; pending security updates are counted at login.
- Known issue: Wi-Fi is set up with nmtui (Tab and arrow keys). The DM250 Wi-Fi is 2.4 GHz only.
