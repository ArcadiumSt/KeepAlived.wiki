# HAProxy-Keepalived 高可用性檢查配置指南

此文檔說明如何設置 HAProxy 與 Keepalived 的高可用性檢查機制。

## 目錄

- [前置檢查](#前置檢查)
- [配置步驟](#配置步驟)
  - [1. 建立檢查腳本](#1-建立檢查腳本)
  - [2. 設定執行權限](#2-設定執行權限)
  - [3. 測試腳本](#3-測試腳本)
  - [4. 配置 Keepalived](#4-配置-keepalived)
  - [5. 驗證配置](#5-驗證配置)

## 前置檢查

在進行任何配置前，請先確認 HAProxy 狀態：

```bash
# 操作前先用這語法確認正確的設定
curl -sf -u admin:123 http://localhost:9000/haproxy-status >/dev/null; echo $?

# haproxy有運行 回傳0 |  0: 表示請求成功
# haproxy無運行 或網址錯誤 回傳 7 | 7: 表示 "Failed to connect to host or proxy"
```

## 配置步驟

### 1. 建立檢查腳本

建立檔案 `/etc/keepalived/check_haproxy.sh`：

```bash
#!/bin/bash

# 配置參數
HAPROXY_STATS_URL="http://localhost:9000/haproxy-status"
HAPROXY_STATS_USER="admin"
HAPROXY_STATS_PASS="123"
TIMEOUT=5

# 檢查 HAProxy 進程
check_process() {
    if ! pgrep haproxy >/dev/null; then
        logger -t "keepalived_check" "HAProxy 進程未運行"
        return 1
    fi
    return 0
}

# 檢查統計頁面
check_stats_page() {
    if ! curl -sf -u "${HAPROXY_STATS_USER}:${HAPROXY_STATS_PASS}" \
        --max-time $TIMEOUT \
        "${HAPROXY_STATS_URL}" >/dev/null; then
        logger -t "keepalived_check" "無法訪問 HAProxy 統計頁面"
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

exit 0
```

### 2. 設定執行權限

```bash
sudo chmod +x /etc/keepalived/check_haproxy.sh
```

### 3. 測試腳本

```bash
# 暫停 HAProxy 服務以測試腳本
sudo systemctl stop haproxy

# 執行檢查腳本
sudo /etc/keepalived/check_haproxy.sh

# 查看日誌
sudo grep keepalived_check /var/log/syslog

# 日誌範例
# 2025-02-14T16:16:14.639478+08:00 11Q00-LB0201 keepalived_check: 無法訪問 HAProxy 統計頁面
```

### 4. 配置 Keepalived

重新啟動 HAProxy：
```bash
sudo systemctl start haproxy
```

編輯 Keepalived 配置文件：
```bash
sudo nano /etc/keepalived/keepalived.conf
```

添加以下配置：
```conf
vrrp_script check_haproxy {
    script "/etc/keepalived/check_haproxy.sh"
    interval 2    # 每2秒檢查一次
    fall 2        # 連續2次失敗才算失敗
    rise 1        # 1次成功就算成功
    user root     # 指定執行用戶
    timeout 3     # 腳本執行超時時間
}

vrrp_instance VI_1 {
    # ... 其他現有配置 ...
    track_script {
        check_haproxy weight 0  # weight 設為 0，只監控狀態不改變優先級
    }
}
```

重新啟動 Keepalived：
```bash
sudo systemctl restart keepalived
```

### 5. 驗證配置

在主要伺服器（擁有 VIP 的機器）上執行：
```bash
# 停止 HAProxy 服務
sudo systemctl stop haproxy

# 觀察 VIP 是否轉移到備用伺服器
ip addr show
```

## 注意事項

- 確保腳本具有適當的執行權限
- 定期檢查日誌以監控系統狀態
- 建議在測試環境中先進行測試
- 記得備份原始配置文件

## 故障排除

如果遇到問題，請檢查：
1. 腳本執行權限
2. HAProxy 統計頁面的訪問權限
3. Keepalived 日誌中的錯誤信息
4. 網絡連接狀態

## 參考文件

- [HAProxy Documentation](http://www.haproxy.org/#docs)
- [Keepalived Documentation](https://www.keepalived.org/manpage.html)
