<p align="center">
  <img src="docs/images/crdito-flow.svg" width="100%" alt="CRDITO · Component Workbench">
</p>
<h1 align="center">LCSC 部品の検索から回路図への配置まで</h1>
<p align="center">実物写真、回路図、フットプリント、3D モデルを同時に確認。Altium Designer や OrCAD Capture への配置と BOM からの一括出力に対応します。</p>
<p align="center">
  <a href="https://github.com/AROLLCHEN/CRDITO-Releases/releases/download/v1.0.17/CRDITO-Setup-1.0.17-win-x64.exe"><strong>ダウンロード</strong></a>
  &nbsp;·&nbsp; <a href="docs/user-guide.md">ガイド (中)</a>
  &nbsp;·&nbsp; <a href="https://github.com/AROLLCHEN/CRDITO/issues">不具合報告</a>
</p>
<p align="center"><sub><a href="README.md">简体中文</a> &nbsp; · &nbsp; <a href="README.en.md">English</a> &nbsp; · &nbsp; <strong>日本語</strong></sub></p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/crdito-dark.png">
    <img src="docs/images/crdito-light.png" width="100%" alt="STM32F030C8T6 の候補一覧、フットプリント寸法と AD ライブラリー出力">
  </picture>
</p>

### デュアルオペアンプで試す

<table>
<tr><th width="33%">01 · 検索</th><th width="34%">02 · 確認</th><th width="33%">03 · 配置</th></tr>
<tr><td valign="top"><code>OPA2192IDR</code> を検索し、A と B を切り替えて電源ピンのあるユニットを確認します。</td><td valign="top">1 番ピン、ピッチ、モデルの向きを確認します。画面下部でプロジェクトの既存フットプリントも選択できます。</td><td valign="top">回路図を開き、下記の手順で配置します。CAD が未接続の場合はライブラリーを出力できます。</td></tr>
</table>

<details>
<summary><strong>オペアンプのピン配置</strong></summary>

OPA4277UA のユニット A。入力、出力、電源ピンの表示位置を確認できます。

<img src="docs/images/opa4277-ad.png" alt="OPA4277UA · AD" width="100%">
</details>

## 部品の検索とプレビュー

**型番が分かる場合**は、LCSC 番号、メーカー型番、キーワードで検索します。例えば `C23922` で STM32F030C8T6 のパッケージ、在庫、数量別単価を確認し、「数据手册」からデータシートを開けます。

**仕様から探す場合**は、検索欄を空にしたまま「筛选」を開きます。チップ抵抗を選び、サイズを 0603、抵抗値を 1～10 kΩ に設定します。ブランド、在庫、価格、データシートの有無で絞り込めます。ローカルライブラリーやお気に入りでも使えます。

- **回路図**：`U?A`、`U?B` などのユニットを切り替えます。自動表示では受動部品は公称値、IC はピンの機能名を優先します。
- **フットプリント**：「尺寸 (mm)」で外形寸法を表示します。「工具 → 测量封装长度」では中心、頂点、辺にスナップしてパッド間隔を測定できます。`Esc` で終了します。
- **4 分割表示**：製品写真、回路図、フットプリント、3D モデルを比較できます。モデルを回転させたり、上面・下面に切り替えたりして、1 番ピンの位置やリードの向きを確認します。

## 回路図への配置

### Altium Designer

プロジェクトの `.SchDoc` を開き、CRDITO の下部でシンボル名とフットプリント名を確認します。候補は選択中のライブラリーに限定されます。プロジェクトのライブラリーのほか、任意の `.PcbLib` を指定できます。

- **標準モード**：「放置到 AD」を選び、回路図のキャンバスをダブルクリックして位置決めを開始し、クリックして配置します。
- **軽量モード**：「视图」から切り替え、部品をダブルクリックします。AD のキャンバスに移動し、部品がカーソルに追従したらクリックします。「连续放置同一器件」で同じ部品を繰り返し配置でき、`Esc` で終了します。

### OrCAD Capture / Allegro

初回またはスクリプトの入れ替え時は Capture を起動します。CRDITO の Cadence モードで **工具 → 注册 Capture 放置脚本** を選びます。軽量モードでは右上の「…」にあります。設計を保存して Capture を再起動し、編集可能な回路図を開いてください。

デュアルオペアンプ `OPA2192IDR` を例に、プレビューで A を選び、「放置到 Capture」を押します。A を配置すると自動的に B へ移ります。B だけを使う場合は先に B を選択します。`Esc` で途中終了できます。

<p align="center">
  <img src="docs/images/opa2192-library-check.png" width="560" alt="OPA2192 の 2 つのユニットとフットプリント"><br>
  <sub>OPA2192IDR · 上段は Capture のユニット A と B、下段は AD と Allegro のフットプリント。ライブラリーの読み戻し結果から再描画。</sub>
</p>

## BOM からの一括出力

検索結果を右クリックすると、別の検索に移っても部品を出力リストに残せます。Excel では **LCSC Part #** または **立创编号** の列見出しを含む範囲をコピーし、「批量导出 → 粘贴 BOM」を選びます。同じ番号はまとめられ、DNP と明記された行は除外されます。

<table>
  <tr>
    <td width="37%" align="center"><img src="docs/images/compact-capture.png" alt="軽量モード · Capture への配置"></td>
    <td width="63%" align="center"><img src="docs/images/batch-export.png" alt="一括出力 · AD ライブラリーと関連ファイル"></td>
  </tr>
  <tr>
    <td align="center"><sub>軽量モード · Capture への配置</sub></td>
    <td align="center"><sub>一括出力 · AD ライブラリーと関連ファイル</sub></td>
  </tr>
</table>

| 出力先 | オプション |
| --- | --- |
| AD | `.SchLib` と `.PcbLib` を個別に作成するか、共通ライブラリーに統合、または指定した既存のペアに追加します。 |
| Capture | `.olb` を新規作成、または既存のライブラリーに統合します。統合前に対象を閉じてください。自動でバックアップされ、同名シンボルは上書きされません。 |
| Allegro | ローカルでコンパイルし、`.dra`、`.pad`、必要に応じて `.psm` の保存先を分けられます。Cadence がなくても Capture XML と Allegro SKILL を出力できます。 |
| 関連資料 | STEP を個別に保存できます。AD 出力ではシンボルとフットプリントの元 JSON、直接リンクのある仕様書 PDF も選べます。 |

Cadence でも既定で AD と同じ EasyEDA Pro のパッドとシルク形状を使います。パッドを維持したままシルクと占有領域を調整することもできます。製造前にはパッド、長穴、極性、モデルの向きをデータシートと照合してください。

## 既存ライブラリーの管理

**個人ライブラリー**　AD と Cadence で同じ部品一覧を使えます。配置またはエクスポートに成功した部品だけが登録されます。検索やプレビューでは登録されません。「库文件 → 添加」では複数のフォルダーを選択したり、表計算ソフトからパスを貼り付けたりできます。

**プライベートライブラリー**　「私有库」で同期フォルダーを選択するか、GitHub または WebDAV に接続します。GitHub では Git for Windows 付属の Git Credential Manager でブラウザー認証を行い、書き込み可能な非公開リポジトリを選択します。対象を 1 件に限る場合は、そのリポジトリの Contents 読み書き権限を持つトークンを使います。接続時は一覧の読み取りだけを行います。各 PC で「同步总库」を押すと、不足している部品とバージョンが同期されます。

「库管理 → 添加本地库文件」で既存ファイルを参照します。シンボルライブラリーでは回路図、フットプリントライブラリーではパッドとシルクを表示します。参照を解除しても元ファイルは削除されません。

- 1 つの OLB に複数のフットプリントフォルダーを関連付けられます。同名の候補がある場合は部品ごとにフルパスでプレビュー対象を指定できます。元のライブラリーは変更されません。
- 取得済みの部品はローカルキャッシュから再利用できます。プロジェクトごとにお気に入りを分類したり、基本部品から抵抗、コンデンサー、ダイオード、コネクターなどを選んだりできます。
- 出力履歴は番号、フォルダー、ファイル名で検索できます。保存先を開いたり、部品を再び出力リストに追加したりできます。

<details>
<summary><strong>インストールと動作環境</strong></summary>

Windows 10/11 x64 対応。インストーラーは管理者権限で実行してください。.NET ランタイム、変換ツール、AD 拡張機能を同梱しています。AD が起動していた場合は再起動します。直接配置と Cadence のネイティブ変換には、別途対応ソフトとライセンスが必要です。

</details>

<details>
<summary><strong>ショートカットと設計ツール</strong></summary>

`Ctrl+F` で検索欄に移動します。`Ctrl` を押しながら割り当て可能なメニュー項目をクリックすると、ショートカットを編集し、競合を確認できます。「工具 → 开关电源计算器」では、降圧、昇圧、反転昇降圧回路についてインダクタンスと出力容量の目安を計算し、式やリップル、ESR の影響を確認できます。

</details>

<details>
<summary><strong>テーマと画面サイズ</strong></summary>

設定の外観メニューでライト、ダーク、青磁、砂色、深海、アイリス、システム連動を選択できます。小さい画面では軽量モードを CAD と並べられます。

</details>

---

<p align="center">
  <a href="CHANGELOG.md">変更履歴</a> · <a href="LICENSE">ライセンス</a> · <a href="docs/THIRD-PARTY-NOTICES.md">第三者ライセンス</a><br>
  <sub>© 2026 AROLLCHEN · CRDITO は各社から独立したツールです。データ提供元の利用規約をご確認ください。</sub>
</p>
