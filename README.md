# Pico1DDC

本プロジェクトは、虹色アリスさんのPico2UltraHiResUSBDDCをベースにRP2040（Raspberry Pi Pico）上で動作する、USB Audio Class 1.0準拠のUSBデジタルオーディオコンバータです。USB経由で受信した2ch PCMを音量調整し、32-bit I²Sで出力します。SRC機能を省くなどCPU負荷を低減しRP2040向けに最適化、再生音の高品質化を目指しました。またMCKL出力を追加して対応DACの拡大をはかりました。

---

## 🔍 概要

本デバイスは、PCなどのUSBホストからオーディオ信号を受け取り、入力と同じサンプルレートのままDACへ出力するUSB-DDCです。RP2040のデュアルコア、Core0がUSB入力、Core1はDMA-PIO出力と作業を分担しています。

---

## ✨ 特長

- USB Audio Class 1.0 準拠（OS標準ドライバで動作）
- SRC（アップサンプリング/フィルタ処理）なしの低負荷動作
- ステレオ PCM 入力（16bit / 24bit）
- クロック系を最適化し、フラクショナルN PLLの影響を排除した低ジッターI2S出力
- MCLK出力（Combo384ライク動作：44.1/48kHz時256fs、88.2/96KHz時128fs） 
- MUTE出力（Combo384ライク動作：LでMUTE解除） 


---
## 強制 NOS mode ##
NOS modeではCore0とCore1で零次ホールドを行い、44.1/48 kHz入力はCore0で4倍、88.2/96 kHz入力はCore0で2倍にし、Core1でさらに2倍して352.8/384 kHzで出力します
これによりDAC-IC内部のアップサンプラーを機能させずNOS-DACと同様ののAnalog出力が得られます

強制NOSモードをONするときは、ターミナルで次のコマンドを打ってからコンパイルします
  "cmake -S . -B build -DNOS_MODE=ON"

強制NOSモードをOFFするときは次のコマンドです
  "cmake -S . -B build -DNOS_MODE=OFF" 


---
## 🔈 入力仕様（USB側）

| パラメータ       | 値                                |
| ---------------- | --------------------------------- |
| オーディオクラス | USB Audio Class 1.0               |
| チャンネル数     | 2ch ステレオ                      |
| ビット深度       | 16bit / 24bit (整数型)            |
| サンプルレート   | 44.1kHz / 48kHz / 88.2kHz / 96kHz |

  　 <img src="image/RP2040_freq.jpg" alt="RP2040 LED" width="40%">


## 🔊 出力仕様（I²S側）

| パラメータ     | 値                                                   |
| -------------- | --------------------------------------------------- |
| フォーマット   | I²S 32bit（左右チャンネル交互）                        |
| MCLK          | 44.1k/48kHz:256fs、88.2/96kHz:128fs                  |
| チャンネル数   | 2ch ステレオ                                          |
| ビット深度     | 固定 32bit（int）                                     |
| サンプルレート | USB入力と同じ（44.1kHz / 48kHz / 88.2kHz / 96kHz）     |

- **MCLK追加と低ジッター化**\
    Sysclock最適化によりフラクショナルN PLLの影響を排除して44.1KHz系のジッターを低減

    - **Before**（RP2350/336MHz動作）  \
      <img src="image/RP2350_i2s.jpg" alt="RP2350 I2S" width="75%"> 

    - **After**（RP2040/88.2MHz動作） \
      <img src="image/RP2040_i2s.jpg" alt="RP2040 I2S" width="75%"> 

---

## 🎧 対応DACチップ

- **TI PCM5102A**
- **ESS ES9023P**
- **ESS ES9218PQ**

その他、32bit I²S インターフェースをサポートする DAC チップで使用可能です。

---

## ⚙ 使用技術・構成

- **RP2040**（Raspberry Pi Pico）
  - XIAO RP2040を推奨
- **DMA + PIO による I²S 出力**
- **マルチコア処理**  
  - Core0：USB受信・音量調整・リングバッファ間のコピー
  - Core1：リングバッファ読み出し・DMA・I²S送信
- **SRC無効**（`ENABLE_SRC=OFF` が標準設定）
  - CPU負荷を低減するためSRC処理コードをプリプロセッサ命令にて削除
- **USB制御**  
  - LUFAベースの USB Audio Class 実装
- **タイミング制御**  
  - timer 割り込み + バッファレートに応じたフィードバック制御

---

## 🔧 ビルド・使用方法

1. VisualStudioCode上でRaspbarryPiPico拡張機能をインストール・有効化してください
2. 本リポジトリをクローンしてください
3. VisualStudioCodeにてCompileを行ってください (コンパイルしたファイルはbuild/srcディレクトリに生成されます)
4. Raspberry Pi PicoのBOOTSELボタンを押しながらPCに接続してください
5. 書き込みが完了すると自動的にOS標準のUSBオーディオデバイスとして認識されます 


---

## 🔧 コンフィグレーション

ピン設定などは `src/common.h` の "User Configurable" 項で変更できます。その他変更を行うときはCopilotに相談するとよいでしょう。

### ピンアサイン

デフォルトでは以下のようになっています（Raspberry Pi Pico / XIAO RP2040）

- **I2S**  
  - I2S MCLK : GP2 (44.1/48kHz: fs x 256, 88.2/96kHz: fs x 128) 
  - I2S DATA : GP26 
  - I2S BCK   : GP27 
  - I2S LRCK : GP28 (I2S_SIDESET_BASE + 1)  
    <img src="image/XIAO_RP2040_PIN_02.png" alt="RP2040 PORT" width="50%"> 

- **MUTE** 
  - MUTE PIN : GP7  LでMUTE解除（Combo384仕様）

- **サンプルレート表示LED**  
  - GP17 : 44.1kHz系 （赤） 
  - GP16 : 48kHz系   （緑） 
  - GP25 : 88.2/96kHz（青） 


---

## 📚 ライセンス

MIT License  
Copyright 2025 ArqAlice   
Modified for RP2040 by Takazine 2026   
Assisted by GitHub Copilot  


---

## 📝 参考文献
- [トランジスタ技術 2025年9月号](https://toragi.cqpub.co.jp/magazine/202509/)
- [Interface ラズパイPico DAC特設ページ](https://interface.cqpub.co.jp/pico_dac/)
- [USB Audio Class 1.0 Spec (USB.org)](https://www.usb.org/documents)
