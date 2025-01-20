# Keepalived 安裝與配置指南

## 目錄
- [1. 簡介](#1-簡介)
- [2. 安裝步驟](#2-安裝步驟)
- [3. 配置說明](#3-配置說明)
- [4. 常用操作](#4-常用操作)
- [5. 監控與維護](#5-監控與維護)
- [6. 故障排除](#6-故障排除)

## 1. 簡介

Keepalived 是一個基於 VRRP 協議的高可用性解決方案，主要用於實現負載均衡器的故障轉移。

### 1.1 主要功能
- 高可用性（HA）
- 負載均衡
- 健康檢查
- VRRP 實現

### 1.2 工作原理
Keepalived 通過 VRRP（Virtual Router Redundancy Protocol）協議實現高可用性：
- 將多台物理服務器虛擬化為一個虛擬路由器
- 通過虛擬 IP (VIP) 對外提供服務
- 自動故障轉移

## 2. 安裝步驟

### 2.1 在 Ubuntu/Debian 上安裝
```bash
# 更新套件庫
sudo apt update

# 安裝 Keepalived
sudo apt install keepalived
```

### 2.2 在 CentOS/RHEL 上安裝
```bash
# 安裝 EPEL 源
sudo yum install epel-release

# 安裝 Keepalived
sudo yum install keepalived

# 安裝相關工具
sudo yum install ipvsadm
```

## 3. 配置說明

### 3.1 基本配置文件
配置文件位置：`/etc/keepalived/keepalived.conf`

#### Master 節點配置範例
```conf
vrrp_instance VI_1 {
    state MASTER
    interface eth0
    virtual_router_id 51  #需注意 同子網路不同組機器 不可重複 同一組則需相同
    priority 101
    advert_int 1
    authentication {
        auth_type PASS
        auth_pass password
    }
    virtual_ipaddress {
        192.168.1.100
    }
    track_script {
        check_haproxy
    }
}
```

#### Backup 節點配置範例
```conf
vrrp_instance VI_1 {
    state BACKUP
    interface eth0
    virtual_router_id 51
    priority 100
    advert_int 1
    authentication {
        auth_type PASS
        auth_pass password
    }
    virtual_ipaddress {
        192.168.1.100
    }
    track_script {
        check_haproxy
    }
}
```

### 3.2 配置參數說明

| 參數 | 說明 |
|------|------|
| state | 指定實例的初始狀態，MASTER 或 BACKUP |
| interface | 指定 VRRP 實例綁定的網卡 |
| virtual_router_id | 虛擬路由器 ID，同一個 VRRP 實例使用相同的 ID |
| priority | 優先級，數值越大優先級越高 |
| advert_int | VRRP 廣播間隔時間（秒） |
| authentication | 認證配置 |
| virtual_ipaddress | 虛擬 IP 地址配置 |

## 4. 常用操作

### 4.1 服務管理
```bash
# 啟動服務
sudo systemctl start keepalived

# 停止服務
sudo systemctl stop keepalived

# 重啟服務
sudo systemctl restart keepalived

# 查看服務狀態
sudo systemctl status keepalived

# 設置開機自啟
sudo systemctl enable keepalived
```

### 4.2 日誌查看
```bash
# 查看系統日誌
sudo grep "Keepalived" /var/log/messages    # CentOS/RHEL
sudo grep "Keepalived" /var/log/syslog      # Ubuntu/Debian

# 使用 journalctl 查看日誌
sudo journalctl -u keepalived -f

# 過濾 Keepalived 相關日誌
grep Keepalived /var/log/messages
```

## 5. 監控與維護

### 5.1 狀態檢查
```bash
# 檢查虛擬 IP 狀態
ip addr show

# 檢查 VRRP 狀態
ip -d link show

# 檢查配置文件語法
keepalived -t
```

### 5.2 常用監控指標
- VRRP 狀態
- 虛擬 IP 可用性
- 服務狀態
- 網絡連接性
- 系統資源使用情況

## 6. 故障排除

### 6.1 常見問題

1. **虛擬 IP 無法漂移**
   - 檢查網絡配置
   - 確認防火牆規則
   - 驗證 VRRP 配置

2. **服務無法啟動**
   - 檢查配置文件語法
   - 查看錯誤日誌
   - 確認權限設置

3. **節點間通信問題**
   - 檢查網絡連接
   - 確認 VRRP 多播
   - 驗證認證設置

### 6.2 故障排除命令
```bash
# 檢查配置文件語法
keepalived -t

# 檢查進程狀態
ps aux | grep keepalived

# 檢查網絡連接
tcpdump -i any vrrp -n

# 檢查系統日誌
journalctl -xe
```

### 6.3 最佳實踐
1. 定期備份配置文件
2. 監控服務狀態
3. 建立故障轉移測試計劃
4. 定期更新軟件版本
5. 保持日誌監控

## 參考資料
- [Keepalived 官方文檔](http://www.keepalived.org
