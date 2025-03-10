# Keepalived 與 HAProxy 整合監控與通知腳本

## 功能概述

使用 Keepalived 配合 HAProxy，通過 `track_script` 檢測 HAProxy 的運行狀態，並在狀態變更時發送通知到 Telegram。以下是完整的配置與步驟。

---

## 1. **檢查 HAProxy 狀態的語法**

```bash
curl -sf http://localhost:9000/haproxy-status >/dev/null; echo $?
```

- **回傳值說明**：
  - `0`：HAProxy 運行正常，請求成功。
  - `7`：HAProxy 停止運行或網址錯誤，無法連接。

---

## 2. **建立 HAProxy 檢查腳本**

### **腳本路徑**：
`/etc/keepalived/check_haproxy.sh`

### **腳本內容**：
````code.bash
#!/bin/bash

# 配置參數
HAPROXY_STATS_URL="http://localhost:9000/haproxy-status"
HAPROXY_STATS_USER="admin"
HAPROXY_STATS_PASS="123"
TIMEOUT=5
LOG_FILE="/var/log/haproxy.log"
HOSTNAME=$(hostname)

# 記錄日誌的函數 - 格式與系統日誌一致
log_message() {
    local severity="$2"
    local timestamp=$(date '+%Y-%m-%dT%H:%M:%S.%6N%:z')
    local pid=$$
    
    # 如果沒有提供嚴重性級別，預設為 WARNING
    if [ -z "$severity" ]; then
        severity="WARNING"
    fi
    
    echo "$timestamp $HOSTNAME keepalived[${pid}]: [$severity]    (${pid}) : $1" >> $LOG_FILE
}

# 檢查 HAProxy 進程
check_process() {
    if ! pgrep -x haproxy >/dev/null; then
        log_message "HAProxy 進程未運行" "ERROR"
#        echo "HAProxy 進程未運行"
        return 1
    fi
    return 0
}

# 檢查統計頁面
check_stats_page() {
    if ! curl -sf -u "${HAPROXY_STATS_USER}:${HAPROXY_STATS_PASS}" \
        --max-time $TIMEOUT \
        "${HAPROXY_STATS_URL}" >/dev/null; then
        log_message "無法訪問 HAProxy 統計頁面" "ERROR"
#        echo "無法訪問 HAProxy 統計頁面"
        return 1
    fi
    return 0
}

# 主檢查
PROCESS_CHECK=$(check_process)
PROCESS_STATUS=$?

STATS_CHECK=$(check_stats_page)
STATS_STATUS=$?

# 如果任一檢查失敗，輸出相應的錯誤信息
if [ $PROCESS_STATUS -eq 1 ]; then
    echo "$PROCESS_CHECK"
fi

if [ $STATS_STATUS -eq 1 ]; then
    echo "$STATS_CHECK"
fi

# 如果任一檢查失敗，則退出
if [ $PROCESS_STATUS -eq 1 ] || [ $STATS_STATUS -eq 1 ]; then
    exit 1
fi

log_message "HAProxy 運行正常" "INFO"
exit 0

````

### **添加執行權限**：
```bash
sudo chmod +x /etc/keepalived/check_haproxy.sh
```

---

## 3. **測試腳本**

### **模擬 HAProxy 停止運行**：
```bash
sudo systemctl stop haproxy
```

### **執行檢查腳本**：
```bash
sudo /etc/keepalived/check_haproxy.sh
```

### **檢查日誌**：
```bash
sudo grep keepalived_check /var/log/syslog
```

---

## 4. **配置 Keepalived**

### **添加檢查腳本到 Keepalived 配置**：

1. **編輯配置文件**：
   ```bash
   sudo nano /etc/keepalived/keepalived.conf
   ```

2. **添加腳本檢查配置**：
   ```conf
   vrrp_script check_haproxy {
       script "/etc/keepalived/check_haproxy.sh"
       interval 2    # 每 2 秒檢查一次
       fall 3        # 連續 3 次失敗才算失敗
       rise 1        # 1 次成功就算成功
       user root     # 指定執行用戶
       timeout 3     # 腳本執行超時時間
   }

   vrrp_instance VI_1 {
       ...
       track_script {
           check_haproxy weight 0  # weight 設為 0，只監控狀態不改變優先級
       }
   }
   ```

3. **重啟 Keepalived**：
   ```bash
   sudo systemctl restart keepalived
   ```

---

## 5. **發送通知到 Telegram**

### **建立通知腳本**

1. **腳本路徑**：
   `/etc/keepalived/notify_telegram.sh`

2. **腳本內容**：
````code.bash
#!/bin/bash

# Telegram 配置
BOT_TOKEN="*********************************7r639U"
CHAT_ID="-*******************"
HOSTNAME=$(hostname)
DATE=$(date "+%Y-%m-%d %H:%M:%S")

# 參數
STATE=${1:-"未知狀態"}
INSTANCE=${2:-"未知實例"}
PRIORITY=${3:-"未知優先級"}
INTERFACE=${4:-"未知接口"}
VIP=${5:-"未知虛擬IP"}

# 狀態文件路徑
STATE_FILE="/var/run/keepalived_${INSTANCE}_state"

# 讀取上一個狀態（如果存在）
if [ -f "$STATE_FILE" ]; then
    PREV_STATE=$(cat "$STATE_FILE")
else
    PREV_STATE="UNKNOWN"
fi

# 保存當前狀態
echo "$STATE" > "$STATE_FILE"

# 判斷移轉方向
TRANSITION=""
if [ "$PREV_STATE" != "$STATE" ]; then
    if [ "$STATE" = "MASTER" ]; then
        if [ "$PREV_STATE" = "FAULT" ]; then
            TRANSITION="⬆️ 服務從故障中恢復並成為主節點 (FAULT → MASTER)"
        else
            TRANSITION="⬆️ 服務移轉回本機 (${PREV_STATE} → MASTER)"
        fi
    elif [ "$STATE" = "BACKUP" ]; then
        if [ "$PREV_STATE" = "FAULT" ]; then
            TRANSITION="⬆️ 服務從故障中恢復為備用節點 (FAULT → BACKUP)"
        else
            TRANSITION="⬇️ 服務移轉至其他節點 (${PREV_STATE} → BACKUP)"
        fi
    elif [ "$STATE" = "FAULT" ]; then
        TRANSITION="️⚠️ 服務進入故障狀態 (${PREV_STATE} → FAULT)"
    else
        TRANSITION="⚠️ 狀態變更 (${PREV_STATE} → ${STATE})"
    fi
else
    TRANSITION=" 狀態重新確認 (${STATE})"
fi

# 構建訊息
MESSAGE="<b>⚠️ Keepalived 狀態變更通知 ⚠️</b>
----------------------------------
 <b>時間:</b> ${DATE}
 <b>主機:</b> ${HOSTNAME}
 <b>變更:</b> ${TRANSITION}
 <b>實例:</b> ${INSTANCE}
 <b>狀態:</b> <code>${STATE}</code>
 <b>優先級:</b> ${PRIORITY}
 <b>接口:</b> ${INTERFACE}
 <b>虛擬IP:</b> ${VIP}
----------------------------------"

# 使用 jq 處理 JSON 並正確編碼
if command -v jq &> /dev/null; then
    JSON_DATA=$(jq -n \
                  --arg chat_id "$CHAT_ID" \
                  --arg text "$MESSAGE" \
                  '{"chat_id": $chat_id, "text": $text, "parse_mode": "HTML"}')
    
    curl -s -X POST "https://api.telegram.org/bot${BOT_TOKEN}/sendMessage" \
         --header "Content-Type: application/json" \
         --data "$JSON_DATA"
else
    MESSAGE_ENCODED=$(echo -n "$MESSAGE" | perl -pe 's/([^a-zA-Z0-9_.!~*'\''()-])/sprintf("%%%02X", ord($1))/ge')
    
    curl -s -X POST "https://api.telegram.org/bot${BOT_TOKEN}/sendMessage" \
         -d "chat_id=${CHAT_ID}" \
         -d "text=${MESSAGE_ENCODED}" \
         -d "parse_mode=HTML"
fi

echo "訊息已發送: ${TRANSITION}"
exit 0
````

3. **添加執行權限**：
   ```bash
   chmod +x /etc/keepalived/notify_telegram.sh
   ```

4. **Keepalived 配置中添加通知腳本**：
   ```conf
   notify_master "/etc/keepalived/notify_telegram.sh MASTER VI_1 101 eth1 '***.***.**.**'"
   notify_backup "/etc/keepalived/notify_telegram.sh BACKUP VI_1 101 eth1 '***.***.**.**'"
   notify_fault "/etc/keepalived/notify_telegram.sh FAULT VI_1 101 eth1 '***.***.**.**'"
   notify_stop "/etc/keepalived/notify_telegram.sh STOP VI_1 101 eth1 '***.***.**.**'"
   ```

5. **重啟 Keepalived**：
   ```bash
   sudo systemctl restart keepalived
   ```

---

## 6. **發送通知情境**

- **`notify_master`**：切換成主節點。
- **`notify_backup`**：切換成備用節點。
- **`notify_fault`**：`track_script` 檢測失敗。
- **`notify_stop`**：Keepalived 進程停止或崩潰。

---

將上述內容保存為 README.md 文件即可上傳至 GitHub！