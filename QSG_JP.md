# φZ-1019 Native Quick Start Guide

対象バージョン：1.0.0

![Editor](img/phiz1019_editor_modern.png)

φZ-1019 Native（以下、φZ-1019）は、CASIO CZシリーズに代表されるPhase Distortion（PD）音源を参考に開発したVSTiです。
φZ-1019の各パラメータの意味は、CASIO CZ-101実機の同名の機能に準じます。

注意：φZ-1019は個人が独自に開発した非公式のソフトウェアです。
カシオ計算機株式会社とは無関係であり、同社の承認・提携・推奨を受けたものではありません。

---

## 1. 導入

### 動作環境
- Windows 11
- VST3に対応したDAW

動作確認は次の環境で行っています。
これ以外のDAWでも動作する可能性はありますが、動作は保証しません。

- Fender Studio Pro 8.2.1.115414（Built on Nov 6 2026）

### インストール
1. `phiz1019native.vst3`フォルダを`C:\Program Files\Common Files\VST3\`（もしくはDAWでスキャン対象に設定しているプラグインフォルダ）へコピーします。
2. DAWでプラグインを再スキャンします。
ベンダー名`Nareshika Works`、プラグイン名`PhiZ1019Native`としてφZ-1019が読み込まれます。
3. \[任意\] Factory Presetを読み込みます。
    1. DAW上でφZ-1019を起動すると[Editor画面](#3-機能概要---editor画面)が表示されるので、[Tone Select Section](#02-tone-select-section)（音色名が表示されている部分）を押下します。
    2. [Browser画面](#4-機能概要---browser画面)に遷移するので、`Import`ボタンを押下します。
    3. ファイル選択画面が開くので、配布zipファイル内の`Presets`フォルダにある`*.vstpreset`ファイルを選択します（複数のファイルを一括で選択できます）。
    4. `Done`ボタンを押下すると、選択した音色が音色リストに追加されます。

---

## 2. 外観と名称

### 画面構成
φZ-1019は、パラメータを編集する[Editor画面](#3-機能概要---editor画面)、音色の選択・追加・削除などを行う[Browser画面](#4-機能概要---browser画面)、情報の表示やSkin・拡大率の選択を行う[Option画面](#5-機能概要---option画面)の3画面から構成されます。

Editor画面とBrowser画面は、[Tone Select Section](#02-tone-select-section)の押下、もしくは`Shift` + {`e`|`b`}（e: Editor, b: Browser）の押下により切り替えます。
また、Browser画面で音色リストが表示されている間は、`Esc`もしくは`Enter`の押下によりEditor画面に戻ります。

|![Editor](img/phiz1019_editor_modern.png)|![Browser](img/phiz1019_browser_modern.png)|
|:---:|:---:|
|Editor画面：音色のパラメータを設定する|Browser画面：音色の選択・追加・削除などを行う|

### Skin
φZ-1019には`Modern`・`Vintage`の2種類のSkinがあります。
Skinは[Option画面](#5-機能概要---option画面)、もしくは`Shift` + {`m`|`v`}（m: Modern, v: Vintage）の押下により切り替えます。

|![Modern skin](img/phiz1019_editor_modern.png)|![Vintage skin](img/phiz1019_editor_vintage.png)|
|:---:|:---:|
|Modern|Vintage|

---

## 3. 機能概要 - Editor画面
Editor画面は次の10個の要素から構成されます。
設定上使用されないパラメータ（使用しないLineなど）は薄く表示され、操作できません。

<table>
<tr>
<td><img src="img/phiz1019_editor_modern.png" alt="Editor" width="100%"></td>
<td><img src="img/phiz1019_editor_modern_component.png" alt="Editor Component" width="100%"></td>
</tr>
</table>

### 01. Title Bar
プラグイン名を表示します。
押下すると[Option画面](#5-機能概要---option画面)が表示されます。

### 02. Tone Select Section
上段にTone、下段にSub Toneの音色名を表示します（Sub Toneは、[Voice Section](#05-voice-section)で`Sub Tone`がONの場合のみ選択できます）。
Editor画面に表示されている方は、ボタンに色が付いて表示されます。
表示されていない方のボタンもしくは音色名を押下すると、Editor画面がその音色に切り替わります。
表示されている方を押下すると、[Browser画面](#4-機能概要---browser画面)に遷移します。
音色名の右側の戻り/送りボタン（◀/▶）、もしくは`Shift` + {`p`|`n`}（p: Previous, n: Next）の押下により、音色リストの前/次の音色を読み込みます。
編集して保存されていない音色には、音色名の左側に`*`が表示されます。

### 03. Oscilloscope
出力波形を表示します。

### 04. Volume
全体の音量を設定します。
VolumeはTone/Sub Toneで共通です。

### 05. Voice Section
Voice関連のパラメータを設定します。
`Sub Tone`がONの場合、Toneに加えてSub Toneが同時に発音されます。
Voice Sectionのパラメータは、Tone/Sub Toneで共通です。
その他のパラメータ（Volumeを除く）は、Tone/Sub Toneごとに独立して設定できます。

### 06. Tune Section
音色の音程を設定します。

### 07. Line Section
Line関連のパラメータを設定します。

### 08. Vibrato Section
Vibrato関連のパラメータを設定します。

### 09. Waveform Section
Lineごとの基本波形を設定します。

### 10. EG Section
LineごとのDCO/DCW/DCAのEGを設定します。
[Waveform Section](#09-waveform-section)の`LINE 1`/`LINE 2`の文字列を押下すると、EG Section全体が折り畳まれます。

---

## 4. 機能概要 - Browser画面
Browser画面は次の6個の要素から構成されます。
Editor画面と共通する要素については、差分のみを記載します。

<table>
<tr>
<td><img src="img/phiz1019_browser_modern.png" alt="Browser" width="100%"></td>
<td><img src="img/phiz1019_browser_modern_component.png" alt="Browser Component" width="100%"></td>
</tr>
</table>

### 01. Title Bar
Editor画面と同様です。

### 02. Tone Select Section
[Preset List](#13-preset-list)で音色を読み込む対象は、Tone/Sub Toneのうちボタンに色が付いている方です。
選択されていない方の音色名を押下すると、対象が切り替わります。

### 04. Volume
Editor画面と同様です。

### 11. Status Bar
操作の案内やエラーメッセージなど、Browser画面の状態を表示します。

### 12. Operation Bar
音色の追加・削除などの操作を行います。
ボタンを押下すると、[Status Bar](#11-status-bar)に操作の案内が表示されます。

#### `New`
音色を新規作成します。

#### `Import`
`*.vstpreset`ファイルを複製して音色を追加します。
複数のファイルを一括で選択できるほか、エクスプローラからのドラッグ&ドロップでも追加できます。

#### `Save`
編集中の音色を上書き保存します。
Editor画面で`Ctrl` + `s`を押下しても保存できます。
`Sub Tone`がONの状態でToneを保存すると、Sub Toneとの組み合わせも併せて保存されます。

#### `Save As`
編集中の音色を新しい音色として保存します。
Editor画面で`Ctrl` + `Shift` + `s`を押下しても同じ操作を行えます。

#### `Rename`
音色名を変更します。

#### `Delete`
音色を削除します。

### 13. Preset List
音色リストを表示します。
音色名を押下すると、Tone/Sub Toneのうち選択されている方にその音色が読み込まれます（選択中の音色をもう一度押下すると、Editor画面に戻ります）。
編集途中（未保存）の状態で音色名を押下すると、編集内容は破棄されます。

Sub Toneの選択中にPreset Listの空き領域を押下すると、Sub Toneが未選択になります。
音色名を右クリックすると、`Show in Explorer`などの操作メニューが表示されます。
音色ファイルが見つからない音色には`missing`、読み込めない音色には`unreadable`と表示されます。

---

## 5. 機能概要 - Option画面
[Title Bar](#01-title-bar)を押下すると表示されます。
バージョンやライセンスなどの情報を表示するほか、Skin（`Skin`）と画面の拡大率（`Size`）を選択できます。

![Option](img/phiz1019_option_modern.png)

---

## 6. MIDI CC
Editor画面のパラメータは、すべてCCで操作できます。
CCの値（0..127）は、各パラメータの範囲に換算されます。

φZ-1019では、ToneとSub Tone、LINE 1とLINE 2がそれぞれ同じパラメータを持つため、同じ種類のパラメータには共通のCC番号が割り当てられています。
音色やLineのパラメータを操作する際は、先にCC 35で操作対象の音色（0..63：Tone、64..127：Sub Tone）を、CC 3で操作対象のLine（0..63：LINE 1、64..127：LINE 2）を選択してください。
表の「対象」が「音色」のCCはCC 35で選択した音色に、「Line」のCCはCC 35で選択した音色のうちCC 3で選択したLineに作用します。
「全体」のCCは、CC 35・CC 3の選択に関わらず作用します。

Toneの音色はProgram Changeで切り替えることができます。

| CC | パラメータ | 対象 | 値 |
|---|---|---|---|
| 3 | 操作対象Line | 全体 | LINE 1, LINE 2 |
| 7 | Volume | 全体 | 0..127 |
| 9 | Line Select | 音色 | 1, 2, 1+1', 1+2' |
| 14..21 | DCO EG Rate 1..8 | Line | 0..99 |
| 22..28 | DCO EG Level 1..7 | Line | 0..99 |
| 29 | DCO EG Sus | Line | OFF, 1..7 |
| 30 | DCO EG End | Line | 2..8 |
| 31 | Tune Oct | 音色 | -1, 0, +1 |
| 35 | 操作対象音色 | 全体 | Tone, Sub Tone |
| 41 | Sub Tone | 全体 | OFF, ON |
| 46..53 | DCW EG Rate 1..8 | Line | 0..99 |
| 54..60 | DCW EG Level 1..7 | Line | 0..99 |
| 61 | DCW EG Sus | Line | OFF, 1..7 |
| 62 | DCW EG End | Line | 2..8 |
| 63 | DCW KF | Line | 0..9 |
| 76 | Vibrato Rate | 音色 | 0..99 |
| 77 | Vibrato Depth | 音色 | 0..99 |
| 78 | Vibrato Delay | 音色 | 0..99 |
| 79 | Sub Vol | 全体 | 1..9 |
| 80 | Tune Fine | 音色 | -100..0..+100 |
| 81 | Modulation | 音色 | OFF, Ring, Noise |
| 82 | Vibrato | 音色 | OFF, ON |
| 83 | Vibrato Wave | 音色 | 1..4 |
| 85 | Detune Oct | 音色 | -3..0..+3 |
| 86 | Detune Note | 音色 | -11..0..+11 |
| 87 | Detune Fine | 音色 | -60..0..+60 |
| 88 | Sub Tone Preset | 全体 | 0..127 |
| 89 | Waveform 1st | Line | 1..8 |
| 90 | Waveform 2nd | Line | OFF, 1..8 |
| 102..109 | DCA EG Rate 1..8 | Line | 0..99 |
| 110..116 | DCA EG Level 1..7 | Line | 0..99 |
| 117 | DCA EG Sus | Line | OFF, 1..7 |
| 118 | DCA EG End | Line | 2..8 |
| 119 | DCA KF | Line | 0..9 |
| 126 | Mono | 全体 | 任意 |
| 127 | Poly | 全体 | 任意 |

---

## 7. ライセンスとクレジット
- 開発：Louis YOSHINAGA
- Webサイト：https://github.com/LouisYOSHINAGA/phiz1019native
- 連絡先：9dutat.e@gmail.com
- ライセンス：φZ-1019は無償で使用できます。
楽曲制作には個人・法人を問わず使用できますが、再配布や、音源・サンプル集などとしての利用には作者の許可が必要です。
使用条件の詳細は、同梱の`LICENSE`を参照してください。
- 使用ソフトウェア：Steinberg VST 3 SDK（MIT License）、VSTGUI（BSD 3-Clause License）、stb_textedit（MIT License）
各ライセンスの全文は、同梱の`THIRD_PARTY_NOTICES.txt`を参照してください。
- VSTは、Steinberg Media Technologies GmbHの欧州およびその他の国における登録商標です。
- その他の製品名は、各社の商標または登録商標です。
