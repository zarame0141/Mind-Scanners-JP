# Mind Scanners 日本語化パッチ 1.1

Steam Windows 64bit版（Build 8791987）向けの非公式パッチです。ゲーム本体は別途必要です。

**[配布ZIPをダウンロード](https://github.com/zarame0141/Mind-Scanners-JP/releases/download/v1.1/MindScanners-JP-1.1.zip)** ・ [画面例と導入方法](https://zarame0141.github.io/Mind-Scanners-JP/) ・ [Steam](https://store.steampowered.com/app/1389550/)

「Code → Download ZIP」にはパッチ本体が含まれません。上の配布ZIPをご利用ください。

![F8で地図の案内を拡大した画面](docs/map.png)

## 導入

1. ゲームを終了し、ZIPの中身をすべて `Mind Scanners.exe` と同じ場所に置きます。ほかのMODと同名のファイルは上書きしないでください。
2. 通常どおり起動し、言語は **English** を選びます。
3. F8を押している間、日本語の文章を拡大表示します。

日本語フォントが必要です。BIZ UDゴシックを優先します。パッチに通信や翻訳モデルは不要です。

1.0からは `BepInEx/plugins/MindJP/ja.tsv` だけを更新できます。独自の修正は先に保存してください。英語に戻すにはゲーム終了後、同じ場所の MindJP フォルダをゲーム外に移してください。

## 翻訳と動作確認

PLaMo 3 Translate 2Bによる事前翻訳をGemma 4 E4Bで校閲し、1.1で337件を修正。4,744件の読み込みと初日の進行を確認しました。全分岐は未検証です。誤訳や文字の見切れ、画像内の英語が残る場合があります。

[不具合報告](https://github.com/zarame0141/Mind-Scanners-JP/issues)には、発生場面と表示された文を添えてください。

## 配布物

BepInEx 5.4.23.6 x64、HarmonyX、Unity Doorstop、表示プラグイン、訳文を収録しています。[BepInEx](https://github.com/BepInEx/BepInEx)のライセンスはZIPに同梱しています。原作プログラム、フォント、セーブデータは含みません。非公式ファンパッチであり、ゲームおよび画面画像の権利は各権利者に帰属します。

SHA-256 `fec2417b1a166d643389ae9850e07fa38474f764c7f08134f58b843a49b024ce`

