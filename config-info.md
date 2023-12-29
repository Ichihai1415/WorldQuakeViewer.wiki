# 設定の詳細情報

2023/12/29 更新(v1.2.0)

## 概要

設定はコントロール画面でできます。設定の詳細は項目を選択すると表示されます。補足があるものは以下に書いてあります。

一番下の文も参考にしてください。**`更新処理無効`は文字の通りですが、設定更新時や読み込み時に自動でチェックされ、1分後に解除されるので注意してください。**

**保存ボタンを押すのを忘れないようにしてください。**

## 設定方法

<div display="flex">
  <img alt="config-data-1" src="images/config-data-1.png" width="49%" />
  <img alt="config-data-2" src="images/config-data-2.png" width="49%" />
</div>

`>`を押すと展開されます。
<br><br><br>

<div display="flex">
  <img alt="config-data-3" src="images/config-data-3.png" width="49%" />
  <img alt="config-data-4" src="images/config-data-4.png" width="49%" />
</div>

一部の設定は`…`や`v`を押して編集できます。
<br><br><br>

## 処理

[0],[1],...とありますが、展開して`Name`のところが取得先名称となります。`Other`は処理できれば自由です。

- `URL`の詳細は[こちら](config-url.md)。

### Update

- `MaxPeriod`: `時間:分:秒`や`日.時間:分:秒`、`時間:分:秒.ミリ秒`などのように指定できます。

- ↑以外は更新検知の対象です。`True`の場合確認します。

### Sound

既定の音声は`Sound`フォルダがなければ内部リソースからコピーされます。

### BouyomiChan

- `Format`: この文を置換して送信されます。詳細は[こちら](config-format.md)。(他のFormatも)
- `TextReplace`: 追加ボタンを押して追加できます。`oldValue`に置換前、`newValue`に置換後の文字を入力してください。(他のTextReplaceも)

### LogE

`Log\{データ元}\{年月}\{日}\{id}.txt`(日時は発生日時(UTC))に保存されます。

## 表示

[0],[1],...とありますが、[0]はコピー用、[1]から表示用です。`追加`ボタンを押して追加できます。

- Dataに指定できるものは以下の通りです。

> - `{データ元}_Latest`: 最新の情報と地図
> - `{データ元}_History`: 履歴
> - `{データ元}_LatestHistory`: 上2つを合わせたもの
> - `All_{上記のもの}`: 取得しているもののすべてのもの
> - `All_LatestMulti`: 最新の情報(地図なし)のマルチ

<br>

- `DisplayTextFormat`: BouyomiChanなどのFormatと同じ

### Colors

地図はマップ生成ツールで。

<div display="flex">
  <img alt="config-view-1" src="images/config-view-1.png" width="49%" />
  <img alt="config-view-2" src="images/config-view-2.png" width="49%" />
</div>

`Red,Green,Blue`または`Alpha,Red,Green,Blue`形式で指定できます。上のようにもできます。(`v`を押して`カスタム`タブを開き、下の2行の四角を右クリックで開きます。)

## その他

- `EMSCqmlIDconv:` Formatで[ID]に置換されるidを自動で変換します。

### LogN

コントロール画面のログタブに表示されるものが動作ログです。

動作ログは`Log\Execution\{年月}\{日}\{年月日時分秒}.log`、エラーログは`Log\Error\{年月}\{年月日}.log`に保存されます。
