# 題目一：活動網頁預期百倍流量，如何確保推廣期間服務正常運作？

## 事前準備（活動前 1-2 週）

**容量規劃與壓測**
- 依預期流量（平日 x100）換算所需的 QPS/併發數，用 k6 / Locust / JMeter 對
  staging 環境做壓力測試，找出系統的瓶頸點（CPU-bound？DB connection？
  第三方 API rate limit？）
- 壓測時同時觀察全鏈路：Ingress → App Pod → Cache → DB，找出最先撐不住的
  那一層，優先處理

**架構面調整**
- **無狀態化**：確認 App 是 stateless，才能單純用水平擴展（HPA）應對流量，
  session 建議搬到 Redis 等外部儲存
- **快取策略**：靜態資源上 CDN（CloudFront），可快取的 API 回應加上
  Redis/Memcached，減少直接打到 DB 的流量；活動頁若內容變動不頻繁，
  甚至可以整頁做邊緣快取
- **資料庫**：評估是否需要 Read Replica 分散讀取壓力、Connection Pool
  （如 RDS Proxy / PgBouncer）避免瞬間大量連線把 DB 打爆
- **非同步化**：非即時性的操作（發送 email、寫入分析資料）改走
  Queue（SQS/Kafka）非同步處理，避免拖慢主要請求路徑

**Kubernetes / 基礎設施層**
- 提前把 HPA 的 `minReplicas`、`maxReplicas` 依壓測結果調整好，並確認
  Cluster Autoscaler / Karpenter 能在活動當下即時把 node 生出來
  （node 開機需要時間，建議提前 **pre-scale**，而不是完全依賴自動擴展現拉現生）
- 檢查 AWS 服務配額（EC2 vCPU limit、ALB 目標數、EIP 數量等），
  避免臨時被 AWS 帳號層級的配額卡住
- 確認 NAT Gateway、ALB 的頻寬/連線數上限是否足夠

**降級與保護機制**
- 針對非核心功能（例如推薦、統計）設計 feature flag，流量過大時可即時關閉，
  保留核心轉換路徑（瀏覽、報名/購買）
- 在 Ingress/API Gateway 層加上 rate limiting、必要時搭配排隊機制
  （如虛擬排隊室），避免瞬間洪峰直接打穿後端
- 設計 circuit breaker，避免某個依賴服務（第三方 API）變慢時拖垮整個系統

## 活動期間

- 提前建立好監控 Dashboard（QPS、錯誤率、延遲、CPU/Memory、DB 連線數、
  佇列長度），並設好告警閾值
- 安排 on-call 人員即時待命，並準備好一鍵降級/擴容的 runbook
- 活動前先手動把資源 pre-warm 好（node、cache、DB connection pool），
  不要等流量進來才開始 scale

## 事後

- Review 監控數據與壓測預期的落差，找出下次還可以優化的地方
- 若使用了臨時擴大的資源（node、RDS instance size），記得排程縮回，
  避免持續產生不必要成本
