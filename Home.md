# 目次
- プロジェクト管理
- 調査
- 参考文献

# プロジェクト管理

## 4月
- 調査
- 開発環境整備

## 5月
- 開発環境整備
- データ収集

## 6月
- データの収集

## 7月
- データの解析

## 8月
- データの解析

## 9月
- シミュレーション

## 10月
- シミュレーション

## 11月
- 取引

## 12月
- 取引結果とシミュレーション結果との比較

# 調査
## 採用する時系列DBについての調査
### 採用基準
- ローカルからBAASに環境を移動しやすいようにdocker containerに対応している
- タイトなスケジュールなため監査ツールに時間があまりかけられない。監査ツールとの相性がよく監査フェーズがある程度省略できる
- ある程度の規模の時系列データを扱うためトラブルが少ないように時系列データ用のデータベースであること（プライマリインデックスがtimeであること）

### 採用候補
- influxDB
    - docker containerに対応している
    - grafanaなどのDB監査ツールにも相性が良い
    - 時系列解析関数がある
- timescaleDB
    - 時系列データベースとしては新しい
    - docker containerに対応している
    - ベースがpostgreなので安定している
    - ベースがpostgreなので技術習得までの時間がかからない

### 採用したデータベース
- influxDB
    - prometheusやgrafanaなど監査ツールが豊富にあり、python clinentもある程度充実していることから採用。また、時系列解析関数が他のOSS TSDBに比べ豊富なことも採用した理由の一つ。

### 参考
- [時系列データベースの比較](https://qiita.com/kanegoon/items/054b53c4c15609d32d3a)
- [時系列DBって結局どれがいいんだっけ #TSDB](https://keyamb.hatenablog.com/entry/2016/04/05/022102)
- [DB-Engines Ranking of Time Series DBMS](https://db-engines.com/en/ranking/time+series+dbms)
- [今、時系列DBが熱い（熱いとは言っていない?)](https://www.slideshare.net/nmrmsys/db-94629867)


## 採用するDB監査ツールについての調査
### 採用基準
- influxDBと相性がある程度よく、OSSであること

### 採用
- Prometheus
- Grafana

### 参考
[Prometheus -> InfluxDB -> Grafana](https://qiita.com/Boccochan/items/ad98a38dc5ec8a0523e9)
[インフラ・サービス監視ツールの新顔「Prometheus」入門](https://knowledge.sakura.ad.jp/11633/)

## 運用環境についての調査
### 候補
- Azure Container Instance
- AWS Fargate
- GCP Cloud Run
- ローカルマシン
- Raspberrypie

### 採用基準
- コストがなるべく低くできるように、まずはローカルマシンでdockerを立ち上げて使用することにする。

### 採用
ローカルマシン上でのdocker運用

## 採用するDB監査ツールについての調査