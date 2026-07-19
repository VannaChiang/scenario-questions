# 題目二：叢集中單一機器回應經常逾時，如何排查？

## 第一步：先止血，隔離問題機器
- 若該機器在 Load Balancer / Service 後方，先確認流量是否仍持續導向它；
  必要時先將其從 LB target group 摘除（或在 K8s 中將 Pod readiness
  設為 not ready），避免持續影響使用者體驗，同時保留現場方便後續排查

## 第二步：確認「異常真的只在這台機器」
- 比對同叢集其他機器的監控指標（CPU、Memory、Disk I/O、Network），
  確認差異，排除是全叢集共通問題（例如上游依賴變慢，剛好這台先撐不住）
- 檢查這台機器是否有明顯不同（不同的 AZ、不同的 instance type、
  剛好跑到某個熱門 pod、最近是否剛重新開機/部署過）

## 第三步：由外而內、由淺入深逐層排查

**基礎設施層**
- `top` / `htop`：CPU 是否被吃滿？有沒有某個 process 異常佔用
- `free -m`、`vmstat`：記憶體是否不足、是否有 swap 頻繁換頁（會嚴重拖慢回應）
- `iostat -x`：Disk I/O util 是否過高，是否有慢碟
- `netstat -s` / `ss -s`：TCP 連線數是否暴增、是否有大量
  `TIME_WAIT`/`CLOSE_WAIT`（連線沒有正常釋放的徵兆）
- 檢查是否有 noisy neighbor（若為共用底層硬體的 VM）

**應用層**
- 檢查該機器上服務的 log，尋找異常的 exception、慢 query、逾時的
  下游呼叫
- 若語言/框架有支援，用 profiler（如 `pprof`、`py-spy`、
  `async-profiler`）對正在跑的 process 做 CPU/heap 快照，
  找出卡住的 function 或是否有 GC 停頓過長
- 檢查 thread pool / connection pool 是否被打滿（例如 DB connection
  pool 耗盡導致後續請求都在排隊逾時）
- 檢查是否有 deadlock 或某個 lock 被長時間持有

**依賴服務層**
- 這台機器連的下游（DB、Cache、第三方 API）是否恰好路由到某個
  異常的 replica/instance，導致只有這台機器受影響
- 檢查 DNS 解析是否正常（有時候是 DNS cache 或 resolver 出問題，
  只影響部分機器）

## 第四步：判斷處置方式
- 若能定位到明確原因（例如某個 process 記憶體洩漏、磁碟將滿），對症處理
- 若短時間內無法定位根因，且服務仍需維持穩定，優先考慮：
  1. 先把該 Pod/機器重啟或直接汰換（K8s 環境很單純，直接
     `kubectl delete pod` 讓它重新調度即可），恢復服務優先
  2. 保留異常機器的 log、監控快照、profiler 結果，事後離線分析根因
     （避免「重啟後問題消失就結案」，導致問題日後重現）

## 考量細節
- 是否有完善的分散式追蹤（tracing，如 OpenTelemetry/Jaeger），
  能直接看到是哪一段呼叫變慢，而不是憑經驗一層層猜
- 監控告警是否夠細（單機層級而非只看叢集平均值），才能在使用者感受到之前
  就先發現「某一台」異常
- 是否有自動化機制（如 K8s liveness probe + 自動重啟、或雲端平台的
  自動汰換不健康主機）作為第一道防線，降低對 on-call 人員即時反應的依賴
