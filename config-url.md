# 取得URLの詳細情報

2023/12/29 更新(v1.2.0)

## 概要

URLを変更することで取得する情報のフィルターなどができます。[この記事](https://qiita.com/Ichihai1415/items/be5b7575246ed54a77e4#%E5%8F%96%E5%BE%97)でも紹介しています。
少し知識が必要なので聞いてくれれば答えます。

GeoJSON形式は、USGSとEMSCでのみ処理可能です(Otherなどでは未対応)。

## USGS

最新の情報の取得なら[Real-time Feeds](https://earthquake.usgs.gov/earthquakes/feed/v1.0/)、過去の情報の取得なら[Earthquake Catalog](https://earthquake.usgs.gov/fdsnws/event/1/)。パラメータの表を基にURLを作ってください。

## EMSC

[FDSN EVENT](https://www.seismicportal.eu/fdsn-wsevent.html) Valueに値を入れ、Generated URLをコピーしてください。失敗するようなら`https://`をつけてください。

## GFZ

[fdsnws-event](https://geofon.gfz-potsdam.de/waveform/builder-event.php) 値を入れ、URLをコピーしてください。

## Early-est

基本的には変える必要はありませんが、取得できないようだったら他のサーバーのものを試してみてください。([alomax.free.fr](http://alomax.free.fr/projects/early-est/monitor.xgz)など)
