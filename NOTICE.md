# 中身の出典とライセンス（NOTICE）

このイメージ（`pomera-dm250-trixie-<版>.img.xz`）に入っている物の出典です。英語の要約は最後にあります。

## 1. Debian のパッケージ

- rootfs のパッケージは、Debian 13（trixie、armhf）の公式リポジトリ（trixie・trixie-updates・trixie-security の `main` と `non-free-firmware`）からインストールした物で、中身は変えていません。下の 2・3・6・6a・6b の独自のパッケージ（カーネル、FDTP、おまけ、X68000 エミュレータ、pomera-stock）は除きます。
- 入っているパッケージとバージョンは、イメージの中で `dpkg-query -W` で確認できます。それぞれのライセンスは、イメージの中の `/usr/share/doc/<パッケージ名>/copyright` にあります。
- ソース: Debian のリポジトリから `apt-get source <パッケージ名>` で取得できます。同じバージョンは https://snapshot.debian.org/ からも取得できます。

## 2. 独自のカーネルと U-Boot

- Linux カーネル 7.3.11（Linux 7.3 ＋ DM250 用のパッチ）、デバイスツリー（RSCE）、U-Boot、`pomera-kernel-tools` のソースは https://github.com/yasoteien/pomera-kernel にあります。以後の更新は、apt リポジトリ（https://yasoteien.github.io/pomera-kernel-apt/ ）から入ります。
- ライセンス: カーネルとパッチは GPL-2.0、U-Boot は GPL-2.0+、スクリプトは GPL-2.0-or-later。詳しくは pomera-kernel の README と LICENSE を参照してください。デバイスツリーの出典も同じ README にあります。

## 3. FDTP

- FDTP 1.23 は https://github.com/yasoteien/fdtp の公開 Release の armhf 用 .deb を、sha256 で照合してそのままインストールしています。ソースとライセンスはそのリポジトリと、イメージの中の `/usr/share/doc/fdtp/copyright` にあります。
- その .deb に入っている `fdtp-dict`（純正の電子辞書を読むツール）は、ソースを公開していないバイナリです。FDTP の本体とは別のプログラムで、ライセンスも別です（同じ copyright のファイルに書いています）。

## 4. Wi-Fi と Bluetooth のファームウェア

- Wi-Fi 本体のファームウェアは Debian の `firmware-brcm80211`（non-free-firmware）です。
- 基板の NVRAM（`brcmfmac43430-sdio.txt`）と Bluetooth の HCD（`BCM43430A1.hcd`）は、Armbian の firmware（https://github.com/armbian/firmware 、commit 2a9e1c19460401443267926181191d57e3ff175d）から取り、sha256 で照合して置いています。入手元と sha256 はイメージの中の `/usr/share/doc/pomera-image-firmware/NOTICE` にあります。

## 5. SD カード先頭のブートローダー

SD カードのセクタ 64〜199（69632 バイト）に、Rockchip の DRAM 初期化バイナリと miniloader（8MiB に置いた U-Boot を読む物）を配置しています。Rockchip が公開している rockchip-linux/rkbin のコンポーネントを、U-Boot の `mkimage -n rk3128 -T rksd` で組んだ物です。ほかで配布されているイメージのコンポーネントは使っていません。

| コンポーネント | rkbin の中の場所 | sha256 |
|---|---|---|
| DDR の初期化 | `bin/rk31/RK3128_DDR_300M_V2.04.bin` | 0251159c…（全桁: 0251159cdbec4b2ece18f78954e9418829d9d79d46d084c542bdbe3e74869b3b） |
| miniloader | `bin/rk31/rk312xminiloaderall.bin` | 18969550…（全桁: 18969550f479d99aeac85084da4df6f3fd1dcdfee5b63c7058ccd5a3af15eb9b） |
| 組んだ物（セクタ 64〜199） | — | f41b3ee5…（全桁: f41b3ee590360499321991a5fbef850d70b96e6d6d71a1b4a9f2cfde416a89e3） |

- 入手元: https://github.com/rockchip-linux/rkbin の commit 97bcee07（2015-05-15、`RKBOOT/RK3128MINIALL.ini` の VERSION 2.20 が指す物）。
- rkbin の LICENSE の要点: 使用・複製・配布を許し、逆コンパイル等と、著作権の表示を消す事を禁じています。この LICENSE が rkbin に入ったのは 2023-07-17 で、上の 2 つのコンポーネントはそれより前にリポジトリのツリーから削除されているため、本ライセンスが適用されるかは不明です（コンポーネントは今も rkbin の公開リポジトリの履歴から入手できます）。
- rkbin の LICENSE の全文:

```text
Copyright © 2017-2023, Rockchip Electronics Co., Ltd. All rights reserved.

BY DOWNLOADING, COPYING, SAVING OR OTHERWISE USING THIS SOFTWARE, YOU
ACKNOWLEDGE THAT YOU AGREE THE SOFTWARE RECEIVED FROM ROCKCHIP IS PROVIDED TO
YOU ON AN "AS IS" BASIS and ROCKCHIP DISCLAIMS ANY AND ALL WARRANTIES AND
REPRESENTATIONS WITH RESPECT TO SUCH SOFTWARE, WHETHER EXPRESS, IMPLIED,
STATUTORY OR OTHERWISE, INCLUDING WITHOUT LIMITATION, ANY IMPLIED WARRANTIES OF
TITLE, NON-INFRINGEMENT, MERCHANTABILITY, SATISFACTORY QUALITY, ACCURACY OR
FITNESS FOR A PARTICULAR PURPOSE. IN NO EVENT SHALL ROCKCHIP BE LIABLE FOR ANY
DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES
HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT
LIABILITY, OR TORT ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF
ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.

Rockchip hereby grants to you a non-exclusive license (a) to use, copy,
distribute the Software; (b) to modify any source code as part of Software (if
any) and sublicense, distribute such modifications.
Except as expressly authorized by Rockchip in writing, you may NOT:
(a) decompile, reverse-engineer, disassemble, or attempt to derive any source
code from the Software;
(b) remove or obscure any copyright, patent, or trademark statement or notices
contained in the Software.
```

（2026-11-23 に https://github.com/rockchip-linux/rkbin の LICENSE をそのまま載せた物）


## 6. おまけ（pomera-extras）

- `/opt/rmp-jukebox`（Retro MIDI Player の Pomera 版）と `/opt/tenmaho`（転生魔法少女は忙しい 第2章・第3章・第4章・第5章・第6章の試作版。実行ファイル・シナリオ・絵・曲・声）は、yasoteien の著作物です。ソースは含みません。**この SD イメージの一部としてだけ配布します。イメージから取り出しての再配布はお断りします（サンプル曲を除く）。** サンプル曲（`/opt/rmp-jukebox/songs/`）は CC BY 4.0 で、[RetroMIDIPlayer-Samples](https://github.com/yasoteien/RetroMIDIPlayer-Samples) と同じものです。作者名を示せば再配布できます。 曲は Google の Lyria、声は Irodori-TTS（モデルは MIT）で作り、編集した物です。
- `/opt/tenmaho` の実行ファイルは Rust の crate を静的リンクしています。各 crate のライセンスとライセンス本文は `/usr/share/doc/pomera-extras/rust-crates/` にあります。ライセンスは crates.io の表示のとおりで、ほとんどの crate は MIT・Apache-2.0・Zlib・0BSD・Unlicense のうち複数から選べます。そのほか、ogg には BSD-3-Clause が適用され、unicode-ident には MIT か Apache-2.0 に加えて Unicode-3.0 が適用されます。
- 画面表示用の文字の画像（`/opt/tenmaho` の `glyphs-*` と、第6章の `battle/gen/atlas.png` の数字・文字）は、Noto Sans CJK JP Bold（SIL Open Font License 1.1）から生成しています。ライセンス本文は `/usr/share/doc/fonts-noto-cjk/copyright` にあります。
- 詳しくは `/usr/share/doc/pomera-extras/copyright` を見てください。

## 6a. X68000 エミュレータ（px68k-pomera）

- `/usr/lib/px68k-pomera`（下記の `system/` を除く）・`/usr/bin/{px68k-pomera,drmhz,x68,x68-get}` は px68k-pomera（https://github.com/yasoteien/px68k-pomera ）のファイルで、ライセンスは GPL-2.0 です。ソースコードは同じリポジトリにあります。px68k-pomera に含まれる FM 音源の実装 fmgen には独自のライセンス条件があり、その README を `/usr/share/doc/px68k-pomera/fmgen-readme.txt` に原文のまま同梱しています。
- `/usr/lib/px68k-pomera/system/` の IPL-ROM・CGROM・Human68k 3.02 は、シャープ株式会社ほか権利者各社が無償公開したソフトウェアです。利用条件は同じディレクトリの `許諾条件.txt` のとおりで、シャープ X シリーズとそのエミュレータ上でのみ利用でき、営利目的での利用は禁止されています。
- 詳しくは `/usr/share/doc/px68k-pomera/README.md` を見てください。

## 6b. 純正エディタを開くパッケージ（pomera-stock）

- pomera-stock 1.0.4（https://github.com/yasoteien/pomera-stock ）は、公開 Release と同じ .deb をそのままインストールしています。ライセンスは MIT です。
- **純正エディタ・ATOK・電子辞書・フォントは、このイメージには含まれていません。** 初回起動の時に、お使いの本体の内蔵メモリから `/var/lib/pomera-stock` に読み取ります。それらの権利は各権利者にあります。第三者に渡さないでください。

## 6c. RTP-MIDI の受信ツール（pomera-rtpmidi）

- pomera-rtpmidi 1.0.0（https://github.com/yasoteien/pomera-rtpmidi ）は、apt リポジトリで配布しているものと同じ .deb をそのままインストールしています。ライセンスは MIT です。libc crate（MIT）を静的リンクしています。

## 6d. ワンセグの視聴（pomera-torne と torne のドライバー）

- pomera-torne 1.0.0（https://github.com/yasoteien/pomera-torne ）は、公開 Release と同じ .deb をそのままインストールしています。ライセンスは AGPL-3.0-or-later です。音声のデコードに Debian の FAAD2（libfaad2、GPL-2.0-or-later）を使います。
- カーネルの torne のドライバーは、mihalinn 氏の torne_drv（https://github.com/mihalinn/torne_drv 、GPL-2.0-only）を、DM250 用に修正したものです。チューナーのチップで動かすコード（`torne_fw_gen.h`）は、coax（https://github.com/Till0196/coax ）の作者が書いたプログラム（Apache-2.0 または GPL-2.0-or-later。ここでは GPL-2.0）から生成したもので、メーカーのファームウェアの複製ではありません。修正を含むソースは pomera-kernel のリポジトリの `torne/` にあります。著作権表示は `/usr/share/doc/pomera-kernel-7.3.11-wk20261228/torne_drv/NOTICE` にあります。
- 「PlayStation」「PS3」「torne」は、株式会社ソニー・インタラクティブエンタテインメントの商標または登録商標です。このイメージと pomera-torne は同社とは関係のない非公式のもので、同社の承認や支援を受けていません。同社のソフトウェアは含みません。

## 7. Mozc のキー割り当て

- ユーザーの Mozc の初期設定（`/etc/skel/.config/mozc/config1.db`）は、Mozc 2.29.5160.102 の `ms-ime.tsv`（Copyright 2010-2018 Google Inc.、BSD 3-Clause）に、Ctrl+Space による IME オン/オフを追加した割り当てになっています。Mozc の著作権表示とライセンス本文は `/usr/share/doc/mozc-data/copyright` 等にあります。

## 8. このイメージ独自のスクリプトと設定

初回起動のスクリプト（パーティション拡張・ユーザーと Wi-Fi の設定・内蔵メモリと辞書の設定）、`pomera-ssh`、`pomera-dpkg-recover`、ログインの案内、設定ファイルは、yasoteien が書いた物で、GPL-2.0-or-later です。イメージの中のスクリプトそのものがソースです（多くのファイルの先頭に SPDX の行があります）。

---

## Summary (English)

- Debian packages: unmodified Debian 13 (trixie, armhf) packages from the official archive (`main`, `non-free-firmware`). List them with `dpkg-query -W`; licenses are in `/usr/share/doc/<package>/copyright`; sources via `apt-get source` or https://snapshot.debian.org/.
- Kernel, device tree, U-Boot, pomera-kernel-tools: sources at https://github.com/yasoteien/pomera-kernel (GPL-2.0 / GPL-2.0+ / GPL-2.0-or-later); later updates come from its apt repository.
- The X68000 emulator px68k-pomera is GPL-2.0 (source: https://github.com/yasoteien/px68k-pomera ); fmgen has its own terms. The included IPL-ROM, CGROM and Human68k 3.02 were released free of charge by Sharp and others and may be used only on Sharp X series machines and their emulators, not for commercial purposes (`/usr/lib/px68k-pomera/system/許諾条件.txt`).
- Extras (pomera-extras: rmp-jukebox and the tenmaho prototype games) are yasoteien's own binaries and assets, without source, distributed only as part of this SD image (no redistribution outside the image). The sample song in `/opt/rmp-jukebox/songs/` is the exception: it is licensed under CC BY 4.0, the same files as in https://github.com/yasoteien/RetroMIDIPlayer-Samples . Rust crate licenses are in `/usr/share/doc/pomera-extras/rust-crates/`. The on-screen glyph images (`glyphs-*`, and the digits and words in chapter 6's `battle/gen/atlas.png`) are made from Noto Sans CJK JP Bold (SIL OFL 1.1; text in `/usr/share/doc/fonts-noto-cjk/copyright`).
- The Mozc keymap template in `/etc/skel` is based on Mozc 2.29 `ms-ime.tsv` (Google, BSD 3-Clause) with Ctrl+Space added.
- pomera-torne 1.0.0 (AGPL-3.0-or-later, https://github.com/yasoteien/pomera-torne ) is the same .deb as the public release; it decodes sound with Debian's FAAD2 (GPL-2.0-or-later). The torne driver in the kernel is a modified torne_drv by mihalinn (https://github.com/mihalinn/torne_drv , GPL-2.0-only); the modified source is in `torne/` of the pomera-kernel repository, and the notices are in `/usr/share/doc/pomera-kernel-7.3.11-wk20261228/torne_drv/NOTICE`. "PlayStation", "PS3" and "torne" are trademarks or registered trademarks of Sony Interactive Entertainment Inc. This image is unofficial and not affiliated with or endorsed by the company, and contains none of its software. The code that runs on the chip of the tuner (`torne_fw_gen.h`) is built from programs written by the author of coax (https://github.com/Till0196/coax , Apache-2.0 OR GPL-2.0-or-later, used here under GPL-2.0); it is not a copy of the maker's firmware.
- pomera-stock 1.0.4 (MIT, https://github.com/yasoteien/pomera-stock ): the same .deb as the public release. The stock editor, ATOK, dictionaries and fonts are not in this image; they are read from your own unit at the first boot.
- FDTP 1.23: the public armhf .deb from https://github.com/yasoteien/fdtp, installed unchanged (checked by sha256). It includes `fdtp-dict`, a separate binary whose source is not published.
- Wi-Fi NVRAM and Bluetooth HCD: from Armbian firmware (commit 2a9e1c19460401443267926181191d57e3ff175d); see `/usr/share/doc/pomera-image-firmware/NOTICE` in the image.
- Boot parts at sector 64: `RK3128_DDR_300M_V2.04.bin` and `rk312xminiloaderall.bin` from rockchip-linux/rkbin commit 97bcee07, packed with U-Boot `mkimage -n rk3128 -T rksd`. Hashes and the rkbin LICENSE are in section 5 above.
- The image's own scripts and settings: GPL-2.0-or-later by yasoteien; the scripts in the image are the source.
