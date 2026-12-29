<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="src/Lcsc2Ad.App/Assets/Crdito-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="src/Lcsc2Ad.App/Assets/Crdito.svg">
    <img src="src/Lcsc2Ad.App/Assets/Crdito.svg" width="104" height="104" alt="CRDITO Logo">
  </picture>
  <h1>CRDITO</h1>
  <p><strong>Altium Designer と Cadence 向けの JLC / LCSC 部品ライブラリーツール</strong></p>
  <p>仕様から部品を探し、シンボル・フットプリント・3D モデルを確認して、配置または一括出力できます。</p>
  <p>
    <a href="README.md">简体中文</a> · <a href="README.en.md">English</a> · 日本語
  </p>
  <p>
    <a href="https://github.com/AROLLCHEN/CRDITO-Releases/releases/latest"><img src="https://img.shields.io/github/v/release/AROLLCHEN/CRDITO-Releases?display_name=tag&style=flat-square&color=0969da" alt="最新リリース"></a>
    <a href="https://github.com/AROLLCHEN/CRDITO-Releases/releases"><img src="https://img.shields.io/github/downloads/AROLLCHEN/CRDITO-Releases/total?style=flat-square&color=1f883d" alt="ダウンロード数"></a>
    <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078d4?style=flat-square" alt="Windows 10/11">
    <img src="https://img.shields.io/badge/EDA-Altium%20%7C%20Cadence-a35c00?style=flat-square" alt="Altium Designer / Cadence">
    <img src="https://img.shields.io/badge/license-Proprietary-555?style=flat-square" alt="プロプライエタリライセンス">
  </p>
  <p>
    <a href="https://github.com/AROLLCHEN/CRDITO-Releases/releases/download/v1.0.14/CRDITO-Setup-1.0.14-win-x64.exe"><strong>CRDITO 1.0.14 をダウンロード</strong></a>
    ·
    <a href="https://github.com/AROLLCHEN/CRDITO-Releases/releases/latest">リリースノート</a>
  </p>
</div>

## はじめに

1. 上の **Windows x64 インストーラー** をダウンロードします。Windows 10/11 用の .NET ランタイムと変換ツールを同梱しています。管理者権限で実行し、保存先を選びます。
2. 上部で **AD** または **Cadence** を選択します。LCSC 番号（例：`C110074`）や型番で検索できます。検索欄が空でも、品種、仕様、在庫、価格で絞り込めます。
3. 部品写真、回路図、フットプリント、3D モデルを並べて確認します。ユニットの切り替えやパッド間隔の測定ができ、検索結果を右クリックすると一括出力リストに追加できます。

| 対象 | 配置 | 出力 |
| --- | --- | --- |
| Altium Designer | SchDoc を開き、「放置到 AD」を選んでキャンバスをダブルクリックします。軽量モードでは部品をダブルクリックし、キャンバス上でクリックして配置します。 | AD を起動せずに `.SchLib` と `.PcbLib` を作成・統合できます。 |
| OrCAD Capture / Allegro | 回路図ページを開き、「放置到 Capture」を選びます。配置すると次のユニットに進み、`Esc` で終了します。 | Capture XML と Allegro SKILL を出力できます。ローカルツールがあれば `.olb`、`.dra`、`.psm`、`.pad`、STEP を個別に保存できます。 |

> **1.0.14 に更新後、Capture を使う場合：** Capture を起動し、CRDITO の Cadence モードで **库管理→ 注册 Capture 放置脚本** を選びます。軽量モードでは **…** 内にあります。設計を保存して Capture を再起動してください。インストールだけでは起動中のスクリプトは切り替わりません。

インストーラーは AD 拡張機能の登録を試みます。起動中の AD は再起動してください。直接配置と Cadence のネイティブ変換には、別途対応ソフトとライセンスが必要です。

## 1.0.14 の変更点

- **複数ユニットの配置**：前のユニットでのマウス操作が次の配置を中断する問題を修正。オペアンプの電源・信号名とユニット記号の間隔も調整しました。
- **共通のフットプリント**：Cadence でも既定で AD と同じ EasyEDA Pro のパッドとシルクを使用します。IPC-7352 による再計算も選べます。
- **ローカルライブラリー**：既存ファイルを参照し、1 つの OLB に複数のフットプリントフォルダーを関連付けて、ピンや仕様を確認できます。
- **一括出力**：BOM の貼り付け、基本部品の追加、出力履歴の確認に対応しました。

<p align="center">
  <img src="docs/images/opa2192-library-check.png" width="730" alt="OPA2192 の Capture シンボルと AD・Allegro のフットプリント"><br>
  <sub>OPA2192IDR の OLB、PcbLib、DRA を読み戻した再描画図です。製造前にはデータシートと実際のライブラリーを照合してください。</sub>
</p>

[操作ガイド（中国語）](docs/user-guide.md) · [変更履歴](CHANGELOG.md) · [問題を報告](https://github.com/AROLLCHEN/CRDITO/issues)

## データとライセンス

部品データは必要に応じて取得します。提供元と権利者の利用規約を遵守してください。CRDITO は独立した相互運用ツールであり、各社の提供・推奨を受けたものではありません。

© 2026 AROLLCHEN · [ライセンス](LICENSE) · [第三者ライセンス](docs/THIRD-PARTY-NOTICES.md)。同梱する改変版 npnp 3.1.0 には非商用ライセンスが適用されます。
