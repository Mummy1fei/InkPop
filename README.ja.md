# InkPop

[简体中文](README.md) · [English](README.en.md) · [繁體中文](README.zh-TW.md) · **日本語** · [한국어](README.ko.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Español](README.es.md) · [Português do Brasil](README.pt-BR.md) · [Русский](README.ru.md)

[変更履歴](CHANGELOG.md) · [リリースとチェックサム](https://github.com/Mummy1fei/InkPop/releases/latest) · [ソースコード](https://github.com/Mummy1fei/InkPop-source)

InkPop は PhotoCraft v0.5.0 をベースにした Windows 向けペイント・画像編集ソフトウェアです。PSD 編集、選択範囲、レイヤーとマスク、調整レイヤー、自由変形、スマートオブジェクトとスマートフィルターなど、Photoshop で馴染みのある操作に対応します。

## Windows ポータブル版

[Windows x64 クリーンポータブル ZIP をダウンロード](https://github.com/Mummy1fei/InkPop/releases/latest). ZIP 全体を展開して `InkPop.exe` を実行します。筆圧を使うには、ペンタブレットのドライバー設定にこの実行ファイルを追加してください。

## PSD 編集とレイヤー合成

PSD のレイヤー、マスク、スマートオブジェクトを編集し、自由変形で選択内容を調整できます。選択範囲は新規調整レイヤーの編集可能なマスクに変換でき、スマートフィルターはスマートオブジェクト間でコピーできます。

[![編集画面 · 選択範囲、レイヤー、マスク](media/inkpop-editing-workbench.png)](media/inkpop-editing-workbench.png)

*編集画面 · 選択範囲、レイヤー、マスク*

## 描画とワークスペース

Photoshop の ABR ブラシと TPL 描画ツールプリセットを読み込み、混合ブラシで色を拾って混ぜられます。F5 の自然な筆致では水彩と油彩を選び、湿り、絵具の量、混合、油彩の厚みを調整できます。ブラシごとの設定、サンプル筆先、3D ブラシ毛、湿った絵具の流れ、ワークスペースの保存にも対応します。

[![ワークスペース · ツールバーとパネルの配置](media/inkpop-workspace-docking.png)](media/inkpop-workspace-docking.png)

*ワークスペース · ツールバーとパネルの配置*

## Camera Raw の色調整とレンズ効果

- **フィルムシミュレーション.** Velvia 50 と Provia 100F を含む Fotufilm の色・トーンプロファイル 47 種類をオフラインで使用できます。サムネイルを 6 カテゴリーから探し、検索やお気に入り登録ができます。強度、明暗、色、退色、暖かさ、ハイライトの柔らかさを調整し、プリセットに保存できます。
- **レンズぼかし.** 画像をクリックして焦点を指定し、焦点範囲、ぼかし量、ボケのハイライト強調を調整できます。ボケの形状は円形、六角形、八角形から選べます。
- **光学とグロー.** 画像の端を固定したまま中央の歪みを調整し、周辺光量と赤・青の放射状色収差も設定できます。フィルムハレーション、レンズブルーム、水平の光条は組み合わせ可能で、半径とハイライトのしきい値を調整できます。

Fotufilm 由来のプロファイルには CC BY-SA 4.0 が適用されます。 [出典、クレジット、改変内容](https://github.com/Mummy1fei/InkPop-source/blob/main/crates/algo/assets/fotufilm/NOTICE.txt).

[![フィルムシミュレーション · サムネイル、お気に入り、微調整](media/inkpop-film-library.png)](media/inkpop-film-library.png)

*フィルムシミュレーション · サムネイル、お気に入り、微調整*

[![光学効果 · フィルムハレーション、レンズブルーム、水平の光条](media/inkpop-camera-raw-optics.png)](media/inkpop-camera-raw-optics.png)

*光学効果 · フィルムハレーション、レンズブルーム、水平の光条*

[配布条件](https://github.com/Mummy1fei/InkPop-source/blob/main/LICENSE-InkPop.md) · [サードパーティのクレジット](https://github.com/Mummy1fei/InkPop-source/blob/main/ATTRIBUTION.md)
