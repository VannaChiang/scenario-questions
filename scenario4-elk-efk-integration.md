# 題目四：新服務如何將日誌串接至既有 ELK/EFK 系統？

## 整體架構選擇
既然題目已有現成的 ELK/EFK 叢集，新服務端只需要專注在「怎麼把日誌送出去」。
在 Kubernetes 環境下，常見作法是採用 **Sidecar 或 Node-level Agent 收集
容器 stdout/stderr**，而不是讓應用程式自己去連 Elasticsearch，理由如下：
- 應用程式不需要處理日誌傳輸失敗、重試、緩衝等邏輯，職責單一
- 即使應用程式當掉，已寫出的 log 仍能被收集，不會遺失

## 建議作法

**1. 應用程式端：輸出結構化日誌（JSON），並寫到 stdout**
- 統一輸出格式，至少包含 `timestamp`、`level`、`service`、
  `trace_id`（分散式追蹤）、`message`、以及必要的
  context 欄位
- 避免自行寫檔案再輪替（log rotation），交給容器平台處理，
  簡化維運複雜度
- 錯誤層級（error/warn）務必包含足夠的上下文（例如 request_id、
  user_id 遮罩後的值），方便之後在 Kibana 排查

**2. 收集層：Node 上部署 Fluent Bit（DaemonSet）**
- 選 Fluent Bit 而非 Fluentd 的原因：資源消耗更小、效能更好，
  適合作為每個 node 都要跑一份的 DaemonSet
- Fluent Bit 掛載 `/var/log/containers`，自動抓取所有 Pod 的
  stdout/stderr，並透過 Kubernetes filter 補上 `namespace`、
  `pod_name`、`container_name`、`labels` 等 metadata，方便在
  Kibana 依服務/namespace 篩選
- 針對 JSON 格式的 log，用 Fluent Bit 的 `parser` 直接解析成結構化欄位，
  而不是整包塞進一個 message 字串，這樣才能在 Kibana 對個別欄位做
  篩選/聚合分析

**3. 輸出到既有 ELK/EFK**
- Fluent Bit 直接 output 到 Elasticsearch/Logstash endpoint（若有
  Logstash 層做二次處理/過濾，則先送到 Logstash）
- Index 命名採用 `<service-name>-<yyyy.MM.dd>` 這類慣例，方便日後
  用 ILM 設定保留天數、自動 rollover 與刪除舊索引，避免叢集儲存空間無限成長
- 在 Kibana 建立對應的 Index Pattern，並為此服務建立基礎的
  Dashboard（錯誤率、關鍵字搜尋常用欄位）

## 考量的細節
- **效能/資源**：Fluent Bit/Fluentd 本身要設定合理的 buffer 與
  retry 機制，避免 ES 叢集短暫壓力大時造成收集端記憶體暴漲；
  必要時在中間加一層 Kafka 作緩衝，解耦收集速度與寫入速度
- **敏感資料遮罩**：日誌內容需避免記錄密碼、信用卡卡號、身分證字號等
  PII，建議在應用層或 Fluent Bit 的 filter 階段就做遮罩/過濾
- **Index 設計與容量規劃**：評估此服務預期的日誌量，設定合理的
  shard 數與 ILM 保留天數，避免影響既有叢集其他服務的查詢效能
- **多租戶隔離**：若多個服務共用同一組 ELK 叢集，考慮用不同 index
  或 index pattern 做區隔，並視需求設定 Kibana 的權限/角色，
  避免不同團隊互相看到不該看的日誌
- **告警整合**：確認是否需要透過 ElastAlert / Kibana Alerting，
  針對特定錯誤模式（如 5xx 錯誤率突增）主動通知，而不是完全依賴
  開發者手動查 Kibana
- **與既有服務的一致性**：沿用叢集既有的 index 命名慣例、欄位命名
  規範，避免新服務自成一格導致跨服務查詢困難
