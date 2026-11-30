![Banner](./.github/banner.svg)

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

## 📖 詳細ドキュメント / Full documentation

この README は要約版です。詳細仕様・履歴・実験記録などの全文は [docs/README-full.md](docs/README-full.md) に移動しました。

- [SomethingBus とは](docs/README-full.md#somethingbus-とは)
- [なぜ作るのか](docs/README-full.md#なぜ作るのか)
- [設計原則](docs/README-full.md#設計原則)
- [ハードウェア構想](docs/README-full.md#ハードウェア構想)
- [Linux ソフトウェア構成](docs/README-full.md#linux-ソフトウェア構成)
- [自動ハードウェア実験ループ](docs/README-full.md#自動ハードウェア実験ループ)
- [最初の対象](docs/README-full.md#最初の対象)
- [マイルストーン](docs/README-full.md#マイルストーン)
- [Safety Model](docs/README-full.md#safety-model)
- [初版でやらないこと](docs/README-full.md#初版でやらないこと)
- [Repository 構成](docs/README-full.md#repository-構成)
- [現在地](docs/README-full.md#現在地)
- [License](docs/README-full.md#license)

---

**Sponsor:** If this project is useful to you, consider [sponsoring @eightman999](https://github.com/sponsors/eightman999).
