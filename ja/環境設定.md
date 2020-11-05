環境設定ではトラッカーの動作に関する設定を行います。環境設定ダイアログはメニューバーのFile (ファイル) → Configuration (設定)またはツールバーのアイコンをクリックで開きます。

## Geneal (全体設定)
### General settings (総合設定)
トラッカーの挙動、表示に関する設定を行います。各項目を選択すると詳細が説明ビューに表示されます。

### Edit settings (エディット設定)
- **Page jump length (ページジャンプ長)** - ページジャンプキーにおけるステップジャンプ間隔を設定します。

### Wave view (オシロスコープ)
- **Frame rate (フレームレート)** - オシロスコープのフレームレートを設定します。

## Sound (サウンド)
### Emulation core (エミュレーション)
使用するYM2608エミュレーターを設定します。  
BambooTrackerは2つのエミュレーションを選択することが出来ます。

- MAME YM2608
- Nuked OPN-Mod

合成精度はNuked OPN-Modが優れていますが、合成速度はMAME YM2608が速いです。

### Audio output (オーディオ出力)
#### API
音声出力の際に使用するAPIを設定します。

#### Device (デバイス)
音声出力するデバイスを設定します。

#### Real chip interface (リアルチップインターフェース)
実際のチップを用いて演奏する際のインターフェースを選択します。[SCCI](http://www.pyonpyon.jp/~gasshi/fm/scci.html)と[C86CTL](http://c86box.com/software.html)を選択することが出来ます。なお、SCCIを使用する際にはscci.dllを、C86CTLを使用する際にはc86ctl.dllをトラッカーと同じディレクトリに配置してください。

### MIDI input (MIDI In)
#### API
MIDI入力の際に使用するAPIを設定します。

#### Device (デバイス)
MIDI入力を行うデバイスを設定します。

### Sampe rate (サンプルレート)
エミュレーターで生成される音声のサンプリングレートを設定します。55466Hzに設定すると最も実際の音源に近い音声になります。

### Buffer length (バッファ長)
音声出力デバイスのバッファ長を設定します。

## Mixer (ミキサー)
ミキサーでは音声の音量を調節します。マスターボリュームスライダーで全体の音量を設定し、FM、SSGの音量調節は各パートの音量スライダーを調節して設定します。

## Appearance (外観)
### Colors (カラースキーム)
各エディターの要素の色の設定します。色の設定(カラースキーム)は.iniファイルとして保存や読み込みが可能です。

#### 各エディターのペインティングレイヤーについて
各エディターは複数のレイヤーの重ね合わせで描画されます。色の設定には、レイヤーの位置を考慮して選択してください。  
以下に各エディターのレイヤー構造を示します。ここではレイヤー1が最下層となります。

**パターンエディター**

- レイヤー11
  - Unfocused shadow
- レイヤー10
  - Mask
- レイヤー9
  - Header text
  - Mute
  - Unmute
  - Header border
- レイヤー8
  - Header background
- レイヤー7
  - Default step text
  - Current step text
  - Default step number
  - Highlighted step 1 number
  - Highlighted step 2 number
  - Note text
  - Instrument text
  - Volume text
  - Effect text
  - Error text
- レイヤー6
  - Border
- レイヤー5
  - Selection background
- レイヤー4
  - Current cell background
- レイヤー3
  - Hovered cell background
- レイヤー2
  - Default step background
  - Current step background
  - Highlighted step 1 background
  - Highlighted step 2 background
  - Current editing step background
  - Current playing step background
- レイヤー1
  - Background

**オーダーリスト**

- レイヤー11
  - Unfocused shadow
- レイヤー10
  - Mask
- レイヤー9
  - Header text
  - Header border
- レイヤー8
  - Header background
- レイヤー7
  - Default row text
  - Current row text
  - Default row number
- レイヤー6
  - Border
- レイヤー5
  - Selection background
- レイヤー4
  - Current cell background
- レイヤー3
  - Hovered cell background
- レイヤー2
  - Default row background
  - Current row background
  - Current editing row background
  - Current playing row background
- レイヤー1
  - Background

**インストゥルメントリスト**

- レイヤー3
  - Default text
- レイヤー2
  - Selected background
  - Hovered background
  - Selected hovered background
- レイヤー1
  - Background

**オシロスコープ**

- レイヤー2
  - Foreground
- レイヤー1
  - Background

### Font and size (フォントとサイズ)
[[パターンエディター]]と[[オーダーリスト]]で使用する文字のフォントとサイズを指定します。各エディタの行には等幅フォントが推奨です。

## Formats (フォーマット)
### FM envelope text (FMエンベロープテキスト)
[[FMインストゥルメントエディター]]でのテキストからのエンベロープ読み込み時に指定するフォーマット(エンベロープセット)を編集することができます。なお、デフォルトでは以下のMML形式のエンベロープデータの読み込みが登録されています。

<table>
  <thead><th>タイプ</th><th>フォーマット</th><thead>
  <tbody>
    <tr>
      <td>FMP</td>
      <td><pre><code>
'@ No
'@ AR,DR,SR,RR,SL,TL,KS,ML,DT
'@ AR,DR,SR,RR,SL,TL,KS,ML,DT
'@ AR,DR,SR,RR,SL,TL,KS,ML,DT
'@ AR,DR,SR,RR,SL,TL,KS,ML,DT
'@ AL,FB
      </code></pre></td>
    </tr>
    <tr>
      <td>FMP7</td>
      <td><pre><code>
'@ FA No
'@ AR,DR,SR,RR,SL,TL,KS,ML,DT,AM
'@ AR,DR,SR,RR,SL,TL,KS,ML,DT,AM
'@ AR,DR,SR,RR,SL,TL,KS,ML,DT,AM
'@ AR,DR,SR,RR,SL,TL,KS,ML,DT,AM
'@ AL,FB
      </code></pre></td>
    </tr>
    <tr>
      <td>MMLDRV</td>
      <td><pre><code>
@No
  AL FB
  AR DR SR RR SL TL KS ML DT1 DT2 AM
  AR DR SR RR SL TL KS ML DT1 DT2 AM
  AR DR SR RR SL TL KS ML DT1 DT2 AM
  AR DR SR RR SL TL KS ML DT1 DT2 AM
      </code></pre></td>
    </tr>
    <tr>
      <td>MUCOM88</td>
      <td><pre><code>
 @No:{
 FB, AL
 AR, DR, SR, RR, SL, TL, KS, ML, DT
 AR, DR, SR, RR, SL, TL, KS, ML, DT
 AR, DR, SR, RR, SL, TL, KS, ML, DT
 AR, DR, SR, RR, SL, TL, KS, ML, DT,""}
      </code></pre></td>
    </tr>
    <tr>
      <td>MXDRV</td>
      <td><pre><code>
@No = {
  AR, D1R, D2R, RR, D1L, TL, KS, ML, DT1, DT2, AME,
  AR, D1R, D2R, RR, D1L, TL, KS, ML, DT1, DT2, AME,
  AR, D1R, D2R, RR, D1L, TL, KS, ML, DT1, DT2, AME,
  AR, D1R, D2R, RR, D1L, TL, KS, ML, DT1, DT2, AME,
  CON, FL, OP
}
      </code></pre></td>
    </tr>
    <tr>
      <td>NRTDRV<br>(VOICE_MODE=0)</td>
      <td><pre><code>
AR, D1R, D2R, RR, D1L, TL, KS, ML, DT1, DT2, AME
AR, D1R, D2R, RR, D1L, TL, KS, ML, DT1, DT2, AME
AR, D1R, D2R, RR, D1L, TL, KS, ML, DT1, DT2, AME
AR, D1R, D2R, RR, D1L, TL, KS, ML, DT1, DT2, AME
      </code></pre></td>
    </tr>
    <tr>
      <td>PMD</td>
      <td><pre><code>
@ No AL FB
  AR DR SR TT SL TL KS ML DT AM
  AR DR SR TT SL TL KS ML DT AM
  AR DR SR TT SL TL KS ML DT AM
  AR DR SR TT SL TL KS ML DT AM
      </code></pre></td>
    </tr>
    <tr>
      <td>VOPM</td>
      <td><pre><code>
@:No
LFO: LFRQ AMD PMD WF NFRQ
CH: PAN FL CON AMS PMS slot_mask NE
M1: AR D1R D2R RR D1L TL KS MUL DT1 DT2 AME
C1: AR D1R D2R RR D1L TL KS MUL DT1 DT2 AME
M2: AR D1R D2R RR D1L TL KS MUL DT1 DT2 AME
C2: AR D1R D2R RR D1L TL KS MUL DT1 DT2 AME
      </code></pre></td>
    </tr>
  </tbody>
</table>

#### エンベロープセットの編集
テキストからのエンベロープ情報の読み込みは、テキスト中の数字を指定したパラメーターに割り当てています。エンベロープセットの編集は、この数字の出現順にどのパラメーターを割り当てるかを決定します。タイプのSkipを選択すると、その数字は読みだされません。

## Keys (キーボード)
### Shortcuts (ショートカット)
キーボードショートカットを設定します。

### Note entry layout (音符入力レイアウト)
BambooTrackerではキーボードを鍵盤に見立てて音符を入力します。ここではパターンでの音符入力時のキーボードレイアウトを設定します。各選択における鍵盤に対応するキーは以下の通りです。

- QWERTY
  ```
  現在のオクターブ+1
   2 3  5 6 7  9
  Q W ER T Y UI O

   現在のオクターブ
   S D  G H J  L
  Z X CV B N M, .
  ```
- QWERTZ
  ```
  現在のオクターブ+1
   2 3  5 6 7  9
  Q W ER T Z UI O

   現在のオクターブ
   S D  G H J  L
  Y X CV B N M, .
  ```
- AZERTY
  ```
  現在のオクターブ+1
   É \  ( - È  Ç
  A Z ER T Y UI O

   現在のオクターブ
   S D  G H J  L
  W X CV B N ,; .
  ```

- Custom (カスタム)
