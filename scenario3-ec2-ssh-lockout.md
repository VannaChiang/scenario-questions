# 題目三：EC2 服務正常運行，但無法 SSH 登入（已排除網路/防火牆問題），如何排查與恢復？

## 排查步驟

**1. 先用雲端平台工具繞過 SSH，確認機器狀態**
- 用 AWS Systems Manager (SSM) Session Manager 嘗試連進去（若有裝
  SSM Agent 且 IAM Role 具備權限），這是完全不依賴 SSH/22 port 的管道
- 若 SSM 也連不上，改用 **EC2 Serial Console** 直接看開機/系統層級的
  輸出，通常能看到卡在哪個階段
- 透過 CloudWatch 查看該 instance 的 CPU/Memory/Disk 指標，若安裝了
  CloudWatch Agent 也可以看到作業系統層級的資源使用狀況，先判斷是否為
  資源耗盡導致的異常

**2. 檢查系統資源是否耗盡（最常見肇因之一）**
- CPU 100%、Load Average 過高：可能有 process 陷入無窮迴圈或 fork bomb，
  導致 SSH daemon 沒有 CPU 時間可以處理新連線
- Memory 用滿甚至觸發 OOM Killer：sshd 或其相關 process 可能被 OOM
  Killer 砍掉，或是系統忙於處理 swap 導致回應極慢（看似「連不上」，
  實際上是慢到 timeout）
- Disk 滿了（`df -h` 若能透過 SSM 看到）：許多服務（含 sshd 的
  session 記錄、`/var/log`、`/tmp`）在磁碟滿的情況下會出現異常行為，
  甚至導致新連線無法建立

**3. 檢查 SSH 相關設定與連線數限制**
- `sshd` process 是否還存活（透過 SSM 執行 `systemctl status sshd`）
- `/etc/ssh/sshd_config` 的 `MaxStartups`、`MaxSessions` 是否被大量
  殘留的半連線（unauthenticated connection）占滿，導致新連線被拒
- fail2ban / iptables 等機制是否誤判來源 IP 並封鎖（雖然題目已排除
  防火牆，但仍建議連 SSM 後複查一次 `iptables -L`）

**4. 檢查是否有排程任務或使用者操作造成影響**
- 是否有 cron job 剛好在該時間點跑了吃資源的批次工作
- 是否有人為誤操作（例如誤刪 sshd 設定檔、誤改了金鑰檔案權限）

## 恢復服務的作法
1. 若能透過 SSM/Serial Console 進入，直接重啟 `sshd` 服務或釋放資源
   （砍掉異常 process、清理磁碟空間）
2. 若完全無法從任何管道進入，且服務本身仍在正常運行、只是想恢復管理權限：
   - stop 該 instance，把它的 root EBS volume 卸下，掛載到另一台正常的 EC2 
     上做離線檢查/修復（例如清理磁碟、修正設定檔），再掛回去重新開機
   - 或透過 AWS 提供的 EC2Rescue / user-data 腳本在下次開機時重設
     SSH 相關設定
3. 事後在 AMI/user-data 中加入 SSM Agent 預設安裝與啟用，確保未來即使
     SSH 有問題，仍有備援的管理管道

## 可能肇因排序（依常見程度）
1. **系統資源耗盡**（CPU/Memory/Disk），導致 sshd 無法回應或被 OOM Killer 砍掉
2. **sshd process 本身異常結束或設定被誤改**（例如誤改
   `sshd_config` 後未 reload 就中斷連線，導致沒有第二次機會修正）
3. **連線數/半連線資源被占滿**（例如遭到掃描工具大量嘗試連線，
   耗盡 `MaxStartups`）
4. 磁碟空間被寫滿（log、tmp 檔案），影響到需要寫入的系統服務

## 考量細節
- 平時是否有部署 SSM Agent 作為 SSH 之外的備援管理通道，這是本題最關鍵的
  預防措施
- 是否有完善的系統層 monitoring（CPU/Mem/Disk/連線數）與告警，
  才能在無法登入「之前」就先發現異常趨勢
- 是否有 Auto Scaling Group + 健康檢查機制，讓異常機器可以被自動替換，
  而不需要每次都手動搶救單一 instance