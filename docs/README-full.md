![Banner](../.github/banner.svg)

# SomethingBus

**日本語** | [English](README_EN.md)

**古い拡張ハードウェアを、Linux から再び扱えるようにするためのオープン FPGA Hardware-in-the-Loop プラットフォーム。**

> 状態: 構想 / ハードウェア PoC 前  
> 最初の対象: AGP GPU。現時点では PowerColor Radeon 9600 系 (`R96LE-C3` 候補) を想定。正確な基板/GPU仕様や PCI 互換ストラップの有無は、改造前に一次資料と実測で確認する。

## SomethingBus とは

SomethingBus は、古い PC 用拡張ハードウェアを現代の Linux ホストから制御・bring-up するための、オープンなハードウェア/ソフトウェア実験基盤です。

役割を次のように分離します。

```text
Local LLM / 開発用ワークステーション
              |
        network / Git
              |
        Linux テストノード
     (Raspberry Pi 3 でも可)
              |
          USB / JTAG
              |
      FPGA Dev Platform
              |
      Something Connector
              |
       Personality Board
       (AGP / PCI / ...)
              |
       レガシーハードウェア
```

FPGA はタイミングの厳しいバス制御とトレース取得を担当し、Linux はテスト実行、bitstream/firmware 配布、ログ回収、上位ドライバを担当します。

Local LLM は任意の開発エージェントとして利用でき、決定論的な実機テスト結果を見ながら RTL / firmware / driver を反復修正します。

## なぜ作るのか

古い拡張カードは通常、それが想定していた世代の PC の中でしか使えません。SomethingBus では、それらを単なる資料として保存するだけでなく、**実行可能なオープンハードウェア/ソフトウェアとして保存・再利用できないか**を試します。

想定する価値:

- PCI/AGP 世代のハードウェア知識の保存
- MMIO、Configuration Space、DMA/GART 系概念、Option ROM、GPU bring-up の実教材
- FPGA + Linux の Hardware-in-the-Loop 教材/実験基盤
- レトロコンピューティングや自作 CPU 用の共通ホスト
- 未整理な古い機器の互換性データを再現可能な形で蓄積
- LLM を使った自動 hardware bring-up の研究・実験

目的は **Radeon 9600 を現代 GPU と競わせることではありません。**

## 設計原則

1. **Linux First**  
   ホスト側ツールは標準的な Linux 上で動作させる。Raspberry Pi OS / Debian ARM64 と Ubuntu x86-64 を主な対象とする。

2. **タイミングは FPGA、制御は Linux**  
   タイミングの厳しいバス処理は FPGA に任せる。Raspberry Pi はコントローラ/テストノードであり、FPGA の代替ではない。

3. **公開可能なインターフェース**  
   回路図、PCB、RTL、firmware、テストプロトコル、driver、互換性結果を公開可能な形で設計する。

4. **自律反復より先に決定論的テスト**  
   LLM は変更案を作れるが、PASS/FAIL の判定は決定論的なテスト系が行う。

5. **物理安全を LLM に委ねない**  
   電圧制限、電源遮断、bus isolation、watchdog、過電流保護は、生成された RTL/ソフトウェアの外側に固定的に存在させる。

6. **最初の1枚が動いてから一般化する**  
   初期開発は既知の1枚に集中する。2台目の異なる機器を独立に対応できた時点を、一般化の最初の証拠とする。

## ハードウェア構想

### SomethingBus Core

再利用可能な FPGA 側の中核。

担当:

- USB/JTAG 側との制御
- bus transaction engine
- programmable clock
- trace capture
- test sequencer
- watchdog
- Personality Board 向け共通インターフェース

最初の PoC では市販 FPGA 開発ボードを使います。初期段階で専用 FPGA Core 基板を設計することは **必須ではありません**。

### Something Connector

FPGA プラットフォームと bus 固有基板の間をつなぐ、再利用可能な mezzanine 型インターフェース。

将来複数の Personality Board を接続できるよう、十分な FPGA I/O、GND、clock、management signal、安全に制御された power/control signal を持たせます。

コネクタ仕様は **まだ未確定** です。

### Personality Board

bus / device 固有の物理インターフェース。

想定例:

```text
Something Connector
    |-- AGP Personality Board
    |-- PCI Personality Board
    `-- 将来の legacy bus
```

最初は AGP Personality Board を想定しています。

## Linux ソフトウェア構成

初期段階は userspace で完結させます。

```text
CLI / Python / C API
        |
 libsomethingbus
        |
       USB
        |
      FPGA
```

将来的には:

```text
Linux kernel
    |
somethingbus driver
    |
DRM/KMS などの subsystem integration
```

通常の Linux GPU (`/dev/dri/...`) として見せることは長期目標であり、PoC の必須条件ではありません。

## 自動ハードウェア実験ループ

開発サーバーと Raspberry Pi 等のテストノードを分離し、次のループを回せる構成を目指します。

```text
1. 前回の RTL / firmware / driver と結果を読む
2. 変更を1つに限定して修正
3. lint / simulation / 必要に応じ formal check
4. FPGA bitstream または software を build
5. Linux テストノードへ配布
6. FPGA を program
7. 固定された安全回路を介して target を power-cycle
8. 決定論的テストを実行
9. counter / trace / 電気計測値を取得
10. machine-readable な結果を生成
11. 成功した進捗を commit
12. 繰り返す
```

結果例:

```json
{
  "test": "config_read",
  "result": "fail",
  "expected_vendor": "0x1002",
  "observed_vendor": "0xffff",
  "target_response_seen": false,
  "bus_contention": false,
  "current_limit_trip": false
}
```

生の波形は必要に応じて保存し、通常は要約された結果だけを開発エージェントへ渡します。

## 最初の対象

現時点の候補:

- PowerColor Radeon 9600 系 AGP card
- 基板表記 `R96LE-C3` とみられる個体
- 128 MB 級

**重要:** ASIC の正確な revision、電気要件、bus-mode strap、reference schematic との対応関係はまだ調査項目です。この README の推測だけを根拠に改造してはいけません。

最初から画面表示を目指さず、通信の成立を小さな段階に分けて確認できることを重視します。

## マイルストーン

### M0 — 資料・電気仕様の確認

- 正確な基板/GPUを特定
- 利用可能な一次資料を収集
- 電源 rail と主要 AGP signal を整理
- 安全な電気条件を定義
- FPGA 開発ボードを選定

### M1 — Linux ↔ FPGA 自動化

Raspberry Pi 3 などの Linux 機から:

- FPGA を program
- test を実行
- trace/counter を回収
- target を安全に power-cycle
- machine-readable な結果を生成

この段階では GPU 通信は不要。

### M2 — Something Connector Rev.0

- FPGA ↔ Personality Board の暫定 interface を確立
- clock generation
- level/interface protection
- current/voltage monitoring
- watchdog と hard power cut-off

### M3 — 最初のデバイス応答

安定した device/configuration ID、またはそれに相当する最初の応答を取得する。

1回だけ読めることではなく、繰り返し同じ結果が得られることを成功条件とする。

### M4 — Option ROM / identification data

該当する場合、device ROM や識別データを読み出し、checksum 一致を確認する。

### M5 — MMIO / memory access

- device resource の検出/割当
- register access の安定化
- 対応可能なら memory read/write test

### M6 — 映像出力

最初の GPU で:

- 基本 display path を初期化
- 既知の test pattern を表示
- 必要なら USB capture device で自動確認

### M7 — 一般化テスト

FPGA Core を作り直さず、**2台目の device/card** を bring-up する。

ここで SomethingBus が「9600専用Hack」ではなく「再利用可能なプラットフォーム」になったかを判定する。

## Safety Model

無人・自動実験は、固定された物理安全制約の内側でのみ許可します。

最低限、将来の基板では以下を検討します。

- target power の保護/制御
- 過電流時の hardware shutdown
- 安全な起動時状態
- bus isolation / output-enable control
- voltage compatibility check
- clock rate limit
- FPGA watchdog
- 手動 emergency power removal
- 計測/test point

生成された RTL から根本的な保護機構を無効化できないようにします。

最初の電気的 bring-up は人間が測定しながら行い、安全が確認されるまでは無人ループを有効化しません。

## 初版でやらないこと

- 現代的 GPGPU / CUDA / AI acceleration
- 初日から AGP 1x/2x/4x/8x 全対応
- Raspberry Pi GPIO からの AGP 直接制御
- ATI/NVIDIA/Matrox/SiS 全機種の自動対応
- 正しい電気検証を LLM の試行錯誤で代替すること
- 市販 FPGA ボードで PoC する前に専用 FPGA 基板を設計すること

## Repository 構成

現時点では意図的に小さく始めます。

```text
README.md       # 日本語
README_EN.md    # English
```

実装開始後の想定:

```text
docs/
hardware/
rtl/
firmware/
host/
drivers/
tests/
compat/
```

必要になるまでは空ディレクトリを増やしません。

## 現在地

ハードウェア設計はまだ固定されておらず、互換性も何も実証されていません。

最初の問いは意図的に狭くします。

> 標準 Linux マシンから FPGA ベースのオープンな実験基盤を介して、1枚の古い AGP GPU を再現可能に bring-up し、その過程を別機器にも使える基盤へ一般化できるか？

できたら、そこから慎重に広げます。

## License

外部 contribution を受け入れる前に決定します。Hardware、HDL、host software、documentation で、それぞれ適切な互換性のある open-source / open-hardware license を採用する可能性があります。

---

**Sponsor:** If this project is useful to you, consider [sponsoring @eightman999](https://github.com/sponsors/eightman999).
