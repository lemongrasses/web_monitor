# AIO System Dashboard 設定手冊

[English version](CONFIG.md)

> **舊版。** 英文版已改為 [Configuration Reference](CONFIG.md)，安裝相關內容移到 [Installation Guide](INSTALL.md)。本手冊將由它們的中文翻譯取代；在那之前內容仍然有效。

本手冊說明儀表板的設定檔放在哪裡、如何安全地修改，以及每一項設定的意義。

**重點摘要：** 隨附的設定檔不需修改即可使用。大部分設定值為 `auto`（啟動時自動偵測）或屬於選填。相機的 IP 位址已預先設定。通常只需要加入光達（LiDAR；隨附設定沒有），或在自動偵測結果不正確時手動指定。

---

## 1. 設定檔的位置

安裝程式會把程式複製到 `/opt/aio-dashboard`。執行中的儀表板**只會讀取**這個檔案：

```
/opt/aio-dashboard/config/dashboard.yaml
```

下載下來的程式碼裡的那一份（`~/web_monitor/config/dashboard.yaml`）只是範本，只在第一次安裝時被複製到 `/opt/aio-dashboard`。之後再修改它不會有任何效果，除非用 `--reset-config` 重新安裝（見下文）。

| 檔案 | 執行中的儀表板會讀取嗎？ |
|------|------------------------|
| `/opt/aio-dashboard/config/dashboard.yaml` | **會** |
| `~/web_monitor/config/dashboard.yaml` | 不會，僅作為新安裝的範本 |
| `/opt/aio-dashboard/config/dashboard.yaml.new` | 不會，更新時保留您的設定後所附的最新範本 |
| `/opt/aio-dashboard/config/dashboard.yaml.bak` | 不會，`--reset-config` 備份的舊設定 |

## 2. 如何修改設定

1. 編輯已安裝的設定檔：
   ```bash
   sudo nano /opt/aio-dashboard/config/dashboard.yaml
   ```
   （也可以執行 `aio-dashboard config`，一次完成開啟編輯器、檢查設定檔與詢問是否重新啟動。）
2. 重新啟動儀表板（設定只在啟動時讀取）：
   ```bash
   sudo systemctl restart aio-dashboard
   ```
3. 確認是否正常啟動，並查看偵測結果：
   ```bash
   systemctl status aio-dashboard --no-pager
   journalctl -u aio-dashboard -n 40 --no-pager
   ```
   也可以打開維護頁面（`http://<jetson-ip>:8081`）：**Network** 頁面會顯示偵測到的 `aio_nav.yaml` 路徑與網路介面，**ROS 2** 頁面會顯示選用的 topic。

**重新啟動權限需要多一個步驟：** 如果修改了哪些系統服務可以重新啟動（`services` 底下的 `restartable` 或 `unit`），也必須重新執行一次安裝程式。允許重新啟動的 sudo 權限是依據已安裝的設定檔產生的：
```bash
cd ~/web_monitor && sudo deploy/install.sh --user jetson
```
`user_unit` 不需要重新執行：它以 `systemctl --user` 重新啟動，不經過 sudo。

### 新裝置的兩種設定方式

- **先安裝，再調整（建議）。** 執行安裝程式，之後只有在需要時才編輯 `/opt/aio-dashboard/config/dashboard.yaml`。
- **先編輯，再安裝。** 在第一次安裝前編輯 `~/web_monitor/config/dashboard.yaml`，安裝時會被複製進去。若裝置上已經裝過儀表板，執行 `sudo deploy/install.sh --user jetson --reset-config` 以您編輯的範本覆蓋已安裝的設定，舊的會保留為 `dashboard.yaml.bak`。

更新程式碼（`git pull` 後執行安裝程式，不加 `--reset-config`）永遠不會覆蓋您已安裝的設定。

### 安裝程式對系統做的變更

除了 `/opt/aio-dashboard` 與其服務之外，`install.sh` 還會讓裝置可以無人值守運作（選配部分見下一張表；安裝程式的其他選項見 README 的 *Deployment*）：

| 變更 | 檔案 | 原因 |
|------|------|------|
| 以 GNSS 時間設定系統時鐘 | `/etc/chrony/conf.d/aio-gnss.conf`（`refclock SHM 2`；只在有安裝 chrony 時） | 裝置斷電後不保留時間，野外也沒有 NTP（第 4.2d 節）。 |
| 核心 panic 後 10 秒重開機 | `/etc/sysctl.d/90-aio-unattended.conf`（`kernel.panic = 10`） | 不必等硬體 watchdog 的 2 分鐘。 |
| 系統紀錄器，電腦的黑盒子（一定安裝） | `aio-sysmon.service`、`/var/log/aio-sysmon`；journal 保存在磁碟：`/etc/systemd/journald.conf.d/aio-persistent.conf`（300 MB） | 卡死、變慢或斷電之後，仍能追查原因（[SYSMON.zh-TW.md](SYSMON.zh-TW.md)）。 |
| 儀表板的 systemd watchdog | `aio-dashboard.service`（`WatchdogSec=60`、`Restart=always`） | 儀表板 60 秒沒有回應就重新啟動；AIO NAV 繼續執行。 |
| 記憶體不足時儀表板不受影響 | `aio-dashboard.service`（`OOMPolicy=continue`） | 核心終止 AIO NAV 或 DSO 時，由自動啟動與 DSO watchdog 把它們帶回來。 |
| 服務使用者的 lingering | `loginctl enable-linger` | 感測器驅動（user unit）在沒有人登入時也能於上電時啟動（`autostart.start_services`）。 |
| 重新啟動的權限 | `/etc/sudoers.d/aio-dashboard` | 只允許 `restartable` 服務的 `systemctl restart`。 |
| Wi-Fi／熱點權限（`wifi`、`hotspot` 部分） | polkit 規則 `50-aio-dashboard-wifi` | 服務使用者可以管理 NetworkManager（第 4.5a 節）。 |
| 封閉的熱點（`hotspot` 部分） | `/etc/NetworkManager/dispatcher.d/50-aio-hotspot` | 不轉送任何進出熱點的封包（第 4.5a 節）。 |
| 系統 journal 保存在磁碟（`sysmon` 部分） | `/etc/systemd/journald.conf.d/aio-persistent.conf`（`Storage=persistent`，300 MB） | 核心訊息在卡死、重開機或斷電後仍然保留（[SYSMON.zh-TW.md](SYSMON.zh-TW.md)）。 |

`sudo deploy/uninstall.sh` 會移除以上全部，但 lingering、紀錄器的紀錄與 journal 的設定除外（紀錄是過去卡死的證據；核心 panic 的設定在下次開機時回到預設）。

### 選配部分

安裝程式有三個選配部分。在安裝程式的選單（第一次執行，或加上 `--choose` 時出現）中選擇，或使用 `--with-<部分>`／`--without-<部分>`。選擇會保存在 `config/installed-options`，之後再執行會安裝相同的部分。其中只有 `replay` 是模組（第 4.12 節）；另外三個是系統上的變更。

| 部分 | 安裝程式 | 安裝的內容 | 設定開關 | 發行包 |
|------|----------|------------|----------|--------|
| `replay` | `--with-replay`／`--without-replay` | `/opt/aio-dashboard` 中的 `aio_dashboard_replay/` 套件 | `modules.replay.enabled`（預設 `true`） | 只有以 `tools/build_release.sh --with-replay` 建置時才有 |
| `wifi` | `--with-wifi`／`--without-wifi` | 只有 polkit 規則；Wi-Fi 的程式一律包含在儀表板中 | `wifi.enabled`（預設 `true`，與這個部分無關：沒有安裝這個部分時面板仍會顯示，但變更會被拒絕） | 程式一律包含 |
| `hotspot` | `--with-hotspot`／`--without-hotspot`（會一併開啟 `wifi`；需要 `dnsmasq`，以及 `nft` 或 `iptables`） | 分享連線的 polkit 權限、NetworkManager dispatcher 腳本、`config/installed-options` 中的 `hotspot` 一詞 | `wifi.hotspot.enabled: auto`（= 已安裝） | 程式一律包含 |

系統紀錄器（`sysmon`）不是選配部分：每台裝置都會安裝，發行包也包含（[SYSMON.zh-TW.md](SYSMON.zh-TW.md)）。

## 3. 需要注意的 YAML 規則

- 一律用**空白**縮排，不可使用 Tab。子項目要縮排在上層項目之下。
- 省略的數值與選項會使用內建預設值。但 `services`、`devices`、`ros.topics` 與 `ros.nodes` **沒有**內建項目：刪除這些區段就等於移除那些項目。請直接修改隨附的設定檔，不要從頭寫一份新的。
- **清單會整個取代預設值。** 如果寫了 `ros.topics`，就要寫出所有需要的 topic，而不是只寫新增的那一個。`ready_requires`、`nodes`、`disk_paths` 也一樣。
- 含有 `:` 或 `#` 的文字請加上引號，例如 `host: "192.0.2.20"`。
- `auto` 是關鍵字，代表該項設定使用自動偵測。

設定寫錯不會讓儀表板停擺：

- **設定檔無法讀取**（YAML 語法錯誤，或不是設定檔）：儀表板改用上次成功啟動時的設定（`state/dashboard.lastgood.yaml`），沒有的話就用內建預設值，並發出故障「Settings file has an error」。
- **數值型別不對**（數字欄位寫成文字、`true` 寫成 `yes`）：該值改用預設值，日誌寫出 `settings: <key>: … is not a valid value; using the default …`，並發出故障「Settings with an invalid value: defaults used」。

重新啟動前可用 `aio-dashboard check` 檢查設定檔。它以儀表板相同的方式載入設定檔，回報 YAML 語法錯誤以及每一個型別不對的值。沒有這個指令時，以下指令只檢查 YAML 語法：
```bash
python3 -c "import yaml; yaml.safe_load(open('/opt/aio-dashboard/config/dashboard.yaml')); print('OK')"
```

相對路徑（例如 `logs/events.jsonl`）是相對於 `/opt/aio-dashboard`。

---

## 4. 設定項目說明

「預設值」是省略該項目時使用的值（內建預設值）。隨附的 `dashboard.yaml` 把某個開關設成不同的值時，表格先寫隨附設定的值，再寫內建值，例如 `true`（內建：`false`）。

### 4.1 `product` 與 `maintenance`：兩個網頁

```yaml
product:      { host: 0.0.0.0, port: 8080 }
maintenance:  { host: 0.0.0.0, port: 8081 }
```

| 項目 | 預設值 | 說明 |
|------|--------|------|
| `host` | `0.0.0.0` | 監聽的網路位址。`0.0.0.0` = 所有網路介面，其他電腦可以開啟頁面；`127.0.0.1` = 只有這台 Jetson 本身可以開啟。 |
| `port` | `8080` / `8081` | 產品頁面／維護頁面的連接埠。`aio-dashboard urls` 與 `aio-dashboard status` 從這裡讀取連接埠。 |
| `maintenance.password_file` | `config/maint_password` | 維護密碼雜湊值存放的位置。`aio-dashboard password` 會寫入這個檔案。沒有這個檔案時，受保護的部分會保持鎖住。 |
| `maintenance.lock` | `all` | `all`：整個維護頁面都需要密碼。`tools`：只有 AIO NAV 設定編輯器與終端機需要（其他維護頁面開放，例如開發用的機器）。 |
| `maintenance.unlock_minutes` | `15` | 登入後這麼多分鐘沒有使用就會自動登出（頁面自己的定時更新不算使用）。 |
| `maintenance.config_test_start` | `true` | 在**維護頁面 → AIO NAV config** 儲存 AIO NAV 設定檔之前，先讓 AIO NAV 以新檔案短暫啟動一次（與網路隔離）；AIO NAV 無法啟動的檔案會被拒絕，並顯示 AIO NAV 的訊息。`false` 時只做規則檢查就儲存。 |
| `product.edit_lever_arms` | `true` | 使用者的**安裝**頁可以修改即時模式 `aio_nav.yaml` 中的桿臂（與 Start／Stop 一樣不需要密碼；數值會檢查、保留舊檔並記錄變更）。`false` 時只能檢視。 |

產品頁面給操作人員使用；維護頁面給工程人員使用，且可以重新啟動驅動程式。若希望維護頁面只能從 Jetson 本機開啟，請設定 `maintenance.host: 127.0.0.1`。

### 4.1a `access`：誰可以開啟網頁

```yaml
access:
  allowed_clients: [192.0.2.50]
```

| 設定 | 預設 | 說明 |
|-----|------|------|
| `allowed_clients` | `[]` | 允許開啟 Product / Maintenance 頁面的電腦 IP 或 CIDR（例如 `192.0.2.0/24`）。其他來源會得到 `403 Forbidden`。本機 `127.0.0.1` 一律允許。留空代表不限制。 |

| `security` | `auto` | 維護頁面密碼與 `allowed_clients` 的總開關。`auto`：開啟，除非安裝程式已關閉（`deploy/install.sh --dev` 或 `--without-security`，會在 `config/installed-options` 記為 `no-security`）。填 `true` / `false` 則以這裡為準。關閉只用於開發測試機：不詢問密碼，任何電腦都能開啟頁面；密碼檔與 `allowed_clients` 都會保留，重新開啟後照原設定生效。 |

請在這裡填入感測器網段上的外部電腦。連上 Wi-Fi 熱點的手機會自動加入（`wifi.hotspot.allow_clients`，第 4.5a 節）。這只是來源 IP 過濾，不是身分驗證，無法防止同一網段內有人偽造該 IP。

### 4.2 `nav`：AIO NAV 資料與 Stopped／Starting／Initializing／Ready／Fault 狀態

| 項目 | 預設值 | 說明 |
|------|--------|------|
| `udp_bind` | `127.0.0.1:9000` | 儀表板接收 AIO NAV 封包的位址。`aio_nav_node` 一律送往 `127.0.0.1:9000`，請勿修改。只有儀表板在監聽：AIO Nav 桌面程式（`aio-nav-ui`）綁定同一個連接埠，所以不要與儀表板同時使用。 |
| `aio_nav_config` | `auto` | AIO NAV 的 `aio_nav.yaml` 路徑。儀表板從中讀取 UDP 目的地（`output_udp`）與輸出頻率（`output_rate`）來顯示。`auto` 會對兩種導航套件（`aio_nav_ros`、`aio_core_nav`）搜尋 `/home/*/<clone>/install/<pkg>/...` 與 `~/.local/opt/<name>/<pkg>/...`，並使用最新的檔案；也可以用環境變數 `AIO_NAV_CONFIG` 指定。修改檔案後約 2 秒內就會生效，而且 **Start**／**Restart** 一定會先重新讀取，讓 AIO NAV 以磁碟上最新的設定啟動。如果修改了目前模式的 ROS domain 或 localhost 設定，儀表板會在啟動後自己重新啟動（幾秒鐘；AIO NAV 不受影響），讓它自己的 ROS 連線跟上。 |
| `expected_rate_hz` | `null` | 預期的封包頻率。`null` = 使用 `aio_nav.yaml` 中的 `output_rate`。 |
| `service` | `aio_nav` | `services` 中哪一個項目代表 AIO NAV。 |
| `package` | `auto` | AIO NAV 是哪個導航套件：`auto` = 找到安裝的那一個（從設定檔路徑的 `share/<pkg>/` 判斷）；兩者都裝時可指定 `aio_nav_ros` 或 `aio_core_nav`。其餘都跟著它決定：`lib/<pkg>/` 資料夾、啟動程式（`aio_nav_ros` 自帶 `aio-nav` / `aio-nav-dso`；`aio_core_nav` 則由儀表板自己的 `bin/aio-nav` 啟動 `aio_nav_node`）與 `output/` 資料夾。維護頁的 ROS 2 與 Network 會顯示偵測到的套件。 |
| `allow_control` | `true`（內建：`false`） | `true` 時，首頁會顯示 AIO NAV 的 **Start / Restart / Stop**。**Start** 會先啟動濾波器再啟動 DSO，**Stop** 兩者一起停止，做法與 AIO Nav 桌面程式相同（程序已在執行就不會重複啟動，所以不會跟桌面程式啟動的那份重複）。啟動的是 aio-nav-ros `install/` 資料夾內的 `aio-nav` 與 `aio-nav-dso`，不需要原始碼。Stop 與 Restart 需要再按一次確認。只有 `access.allowed_clients` 內的電腦連得到頁面。 |
| `control_group` | `[aio_nav, dso]` | Start/Stop 作用在 `services` 的哪些項目，依序啟動。每個項目都需要設定 `launch`。 |
| `startup_grace_s` | `3.0` | 儀表板啟動後的這段時間內，還在確認 AIO NAV 是否執行時顯示「Unknown」。 |
| `startup_timeout_s` | `60` | AIO NAV 啟動後，在第一筆輸出到達前顯示 **Starting**。超過這段時間仍沒有輸出，狀態就變成 **Fault**（「running but sends no navigation output」）。AIO NAV 沒有執行、也沒有人要求它執行時是 **Stopped**，永遠不算故障。 |
| `stale_warn_s` | `0.5` | 封包超過這個秒數未更新時，UDP 輸出顯示 **Stale**。 |
| `stale_fault_s` | `2.0` | 封包超過這個秒數未更新時，UDP 輸出顯示 **Lost**，狀態變成 **Fault**。 |
| `low_rate_ratio` | `0.8` | 實測頻率低於預期頻率的這個比例時，UDP 輸出顯示 **Low rate**。 |
| `flag_active_s` | `1.0` | 濾波器最後一次使用 ZUPT、ZIHR、NHC、VUPT 之後，對應指示燈保持 **Active** 的時間。 |
| `ready_requires` | `[alignment, heading_valid, fine_alignment]` | 必須全部成立才算 **Ready** 的濾波器旗標，在此之前狀態為 **Initializing**。可用值：`alignment`、`heading_valid`、`fine_alignment`。 |
| `trajectory.recent_window_s` | `60` | 以完整細節顯示的最近軌跡長度（秒）。 |
| `trajectory.recent_hz` | `10` | 最近軌跡每秒保留的點數。 |
| `trajectory.older_hz` | `1` | 較早軌跡每秒保留的點數。 |

整體狀態的判斷方式：

- **Fault**：AIO NAV 沒有在執行，或超過 `stale_fault_s` 秒沒有收到封包。
- **Initializing**：有收到封包，但 `ready_requires` 的旗標還沒有全部成立。
- **Ready**：AIO NAV 正在執行、封包即時，且對準（alignment）已完成。

GNSS、相機、LiDAR 與網路只會產生提示，永遠不會讓 Ready 變成 Fault。狀態要改變，條件必須持續約 0.5–1 秒；從異常恢復到 Ready 則必須穩定約 2 秒。這些時間是內建的，無法設定。

> 總覽頁面上的「Sending to …」位址**不是**在這裡設定的，而是來自 AIO NAV 的 `aio_nav.yaml` 中的 `output_udp`。請在那裡修改，然後重新啟動 AIO NAV 與儀表板。

### 4.2a `readiness`：READY 需要哪些條件（以及告訴車端什麼）

儀表板維護一份 *readiness* 快照：給車端的狀態（`BOOTING`、`CHECKING`、`NAV_STARTING`、`KEEP_STILL`、`MOVE_STRAIGHT`、`REFINING`、`READY`、`DEGRADED`、`FAULT`、`MAINTENANCE`）、操作人員該做的動作，以及兩組位元遮罩：成立條件（哪些條件正常）與不可用原因（所有不可使用輸出的原因）。網頁、`GET /api/readiness` 與 0x05 狀態封包（第 4.2c 節）顯示的都是同一份快照。

READY 需要 AIO NAV 正在執行、輸出即時、`nav.ready_requires` 的旗標都成立；在環境有 RTK 的地方還需要 **RTK**：GNSS 位置至少為 RTK 浮動解（`require_rtk`，以及下方的環境）。`require` 可以再增加其他條件。

| 項目 | 預設值 | 說明 |
|------|--------|------|
| `require_rtk` | `auto` | READY 是否需要 GNSS 位置至少為 `gnss_min_quality`（RTK 浮動解）。`auto`：環境有 RTK 的地方才需要（見下方「環境」）。`true`／`false`：不論偵測結果，一律需要／一律不需要。在產品頁面的**設定**頁（環境卡片；選「否」會先確認）或**維護頁面 → Overview → Readiness for the vehicle**（需要密碼）做的選擇優先於這個值：會記錄在事件紀錄，並保存在 `state/environment.json`，直到改回自動。之前存在 `state/readiness.json` 的 RTK 開關仍然有效，直到有新的選擇取代它。 |
| `require` | `[]` | READY 的額外條件，可選：`imu`（IMU topic 正常）、`gnss`（接收機有位置）、`gnss_quality`（品質至少為 `gnss_min_quality`）、`dso`（DSO 里程計即時且有效）、`vehicle_route`（核心有通往 `output_udp` 目的地的路由）、`storage`（磁碟用量低於 `system.disk_warn_percent`）。 |
| `stable_s` | `2.0` | 條件必須持續成立這麼久，READY 才會採計。 |
| `loss_s` | `1.0` | 條件一旦被採計，要持續失敗這麼久才會被撤銷，避免偶爾掉一筆資料就讓 READY 跳動。 |
| `gnss_min_quality` | `float` | `gnss_quality` 的門檻：`spp`、`float` 或 `fixed`。驅動程式未標示類型、但水平不確定度（1σ）在 1 公尺以內的位置視為 float（這種情況出現在 RTK 浮動解期間）。 |
| `gnss_stable_s` | `3.0` | `gnss_quality` 使用的 `stable_s`。 |
| `gnss_loss_s` | `3.0` | GNSS 使用的 `loss_s`：RTK 可以中斷多久（樹木、橋下）才讓 READY 變成 DEGRADED。請依場地調整。 |
| `imu_topic` | `auto` | `imu` 條件使用 `ros.topics` 中的哪一個項目。`auto` = group 為 `nav` 的第一個。採用的是 topic 的*狀態*而非原始延遲，因此搭配 `ros.sampling` 也能正確運作。 |
| `dso_stale_s` | `1.0` | DSO 里程計超過這個時間沒有更新即視為未就緒。 |
| `dso_only_with_vupt` | `true` | `require` 含 `dso` 時，只有在 `aio_nav.yaml` 開啟 `Odometry.vupt`（AIO NAV 有使用 DSO）時才要求 DSO。 |
| `still_gyro_rad_s` | `0.05` | 「車輛靜止」以最近 2 秒的 IMU 資料判斷：最大角速率（rad/s）。停車、引擎發動時低於 0.035；行駛時高於 0.17。 |
| `still_accel_std` | `0.15` | 加速度大小的離散程度（m/s²）。停車時低於 0.16；行駛時高於 0.6。 |
| `still_speed_m_s` | `0.3` | 接收機有 GNSS 位置時，其回報的速率也必須低於此值（m/s）。 |
| `still_speed_topic` | `/openrtk330/odometry` | 速率的來源（接收機內建 INS 輸出的 odometry topic）。`""` = 只用 IMU。 |

每次自動啟動前（4.2b）以及安裝頁的**儲存並重新啟動**都會用到「車輛靜止」。以上四個值是預設值：在**維護頁面 → Still detection** 於車上量測的門檻會取代它們（保存在 `state/still_limits.json`；*Back to defaults* 會移除）。

**環境**（網路、RTK、車輛）。裝置在每個健康檢查週期判斷自己所在的環境。偵測到的變化要維持 10 秒才算數。

| 項目 | 值 | 怎麼偵測 |
|------|----|----------|
| 網路 | 網路線／Wi-Fi／沒有／未知 | 對外連線是否正常（`network.internet_check`），以及經由哪個網路介面（預設路由；無線網卡為 Wi-Fi）。尚未檢查，或 `internet_check: []` 時為未知。 |
| RTK 修正資料 | 是／否／未知 | 這次上電後收到過 RTK 修正資料，或出現過 RTK 浮動解／固定解，就是「是」。維持到下次上電，儀表板重新啟動也不變：在橋下短暫中斷仍算是有 RTK 的地方，所以 READY 後失去 RTK 會變成 DEGRADED。接收機沒有設定 NTRIP（GNSS 診斷資訊：修正資料未啟用），或設定了 NTRIP 但沒有網路時為「否」。其他情況為「未知」（例如沒有診斷資訊的舊版驅動）。 |
| 連接車輛 | 是／否 | `aio_nav.yaml` 有車端位址（`output_udp`）時為「是」。使用者頁面依它決定說法：為「否」時，總覽頁面沒有「車端連線」步驟，就緒時顯示「正在記錄，資料可用」（操作手冊第 3.1、3.2 節）。 |

READY 是否需要 RTK，依序決定：頁面上的選擇；沒有時，`require_rtk` 為 `true` 或 `false` 就照它；再沒有時，看偵測到的 RTK（未知視為需要，較保守的選擇）。選擇保存在 `state/environment.json`。RTK 與連接車輛可以手動設定（網路不行）：`POST /api/environment`（使用者頁面）或 `POST /api/maint/environment`（需要密碼），內容為 `{"key": "rtk" | "vehicle", "value": true | false | null, "confirm": bool}`；`null` 表示改回自動，`"rtk"` 設為 `false` 需要 `"confirm": true`。對同一路徑 `GET` 會回傳目前的環境；`/api/settings` 與 `/api/state` 也以 `environment` 包含它。舊的 `POST /api/settings/rtk` 與 `/api/maint/readiness/rtk`（`{"required": bool}`）仍可使用，設定的是 RTK 這一項。

某次導航執行一旦達到 READY，之後若必要條件（或對準）失效，會進入 **DEGRADED**，動作為「停止使用導航」，而不會回到對準提示：此時車輛可能正在行駛。若是 AIO NAV 本身在 READY 後停止，狀態為 **FAULT**、動作 **SAFE_STOP**（*AIO NAV stopped after it was ready*），儀表板重新啟動後也一樣，直到 AIO NAV 再次執行。新的一次執行（AIO NAV 重新啟動）才會重新開始流程。

> 需要 RTK 時，沒有 RTK（只有 SPP）的場地永遠不會 READY。若裝置在那裡誤判有 RTK，請在設定頁把 RTK 選為「否」。
> `require` 中若有不認得的名稱（打錯字），會以 `CONFIG_INVALID` 讓 READY 無法成立，而不是被忽略。

### 4.2b `autostart`：不需操作人員的 AIO NAV

AIO NAV 預設為全自動：開機後自動啟動、失敗後重新啟動，而且自動啟動永不放棄。

| 項目 | 預設值 | 說明 |
|------|--------|------|
| `enabled` | `auto` | 自動啟動 AIO NAV 與 DSO（`nav.control_group`）。`auto`：自動啟動，除非安裝程式已關閉（`deploy/install.sh --dev` 或 `--without-autostart`，保存為 `no-autostart`）；`true`／`false` 則以這裡為準。需要 `nav.allow_control: true`：隨附設定有開啟，內建預設值沒有，所以少了那一行就不會自動啟動。關閉 = 只能在總覽頁手動啟動／停止。 |
| `prerequisites` | `[imu]` | 啟動前必須成立的 readiness 條件（見 4.2a，例如 `imu`、`gnss`），避免在感測器尚未就緒時啟動 AIO NAV。 |
| `prerequisite_stable_s` | `2.0` | 前置條件需要持續成立的時間。 |
| `prerequisite_timeout_s` | `120` | 超過這個時間仍缺少前置條件即為 **Fault**（例如「IMU data not available after 120 s」）。它會繼續等待，條件一出現就啟動。等待車輛靜止或等待時鐘都不算故障。 |
| `require_still` | `true` | 只在車輛靜止時啟動（4.2a）：AIO NAV 的第一個對準步驟需要靜止，而且啟動可能發生在行駛中當機或 watchdog 重開機之後。 |
| `still_stable_s` | `5.0` | 啟動前車輛需要靜止的時間。 |
| `start_services` | `[drivers]`（內建：`[]`） | 具有 `user_unit` 的服務，等待啟動期間若沒有在執行就先啟動。操作人員停掉的服務不會被啟動；開機初期使用者的服務管理員還沒回應前也不會啟動。`install.sh` 會為服務使用者開啟 *lingering*，讓這個 user unit 在沒有人登入時也能於開機啟動。 |
| `retry_backoff_s` | `[5, 15, 30, 60]` | 每次嘗試之間的等待時間，最後一個值會一直重複。次數以這次開機為範圍保存（儀表板重新啟動不會縮短等待），達到 READY 後重新計算。 |
| `max_attempts` | `0` | `0` = 永不放棄。填數字則在該次數後停止（*automatic start gave up*；按 **Start** 再試一次）。 |
| `stale_grace_s` | `10.0` | AIO NAV 在執行但輸出停止、輸入正常時，給它這麼久恢復，之後停止再重新啟動。若有輸入缺少（沒有 IMU 資料、沒有有效時間）則讓它繼續執行，因為重新啟動也沒用：*Waiting for …; AIO NAV may resume by itself*。 |

開機流程為：BOOTING → CHECKING（必要時啟動感測器驅動、IMU 資料、系統時鐘與 GNSS 時間一致（4.2d）、車輛靜止）→ NAV_STARTING（AIO NAV，接著 DSO）→ KEEP_STILL → MOVE_STRAIGHT → REFINING → READY（RTK 浮動解）。啟動是否成功只看 AIO NAV：DSO 會一起啟動，DSO 的失敗交給 DSO watchdog（4.7a）處理，絕不會因此重新啟動 AIO NAV。已安裝的裝置會保留自己的設定；請與 `dashboard.yaml.new` 比較，或以 `--reset-config` 重新安裝。

固定適用的規則：

- **Stop**（Overview 或維護頁面）會讓自動啟動進入**暫停（hold）**，直到有人按 **Start**／**恢復**，或下次上電。儀表板重新啟動後暫停仍然有效。
- **READY 之後**若 AIO NAV 停止或輸出停止，會立即告訴車端 **SAFE_STOP**；車輛靜止 `still_stable_s` 後才會再次啟動 AIO NAV。
- 斷電時 AIO NAV 正在執行不算當機：下次上電會直接再啟動它。
- 已經在執行的程式（儀表板重新啟動、桌面程式啟動的）會被接管，絕不會重複啟動。
- AIO NAV 應只由一個管理者負責。開啟 `autostart` 時，若 `aio-nav.service` 被設為開機自動啟動，會判定為 **Fault**（`OWNERSHIP_CONFLICT`）。開啟 `autostart` 時，`install.sh` 不會把它設為開機啟動，若已設定則會取消；只開啟 `nav.allow_control` 時則只會提出警告。

### 4.2c `status_udp`：給車端的 0x05 狀態封包

| 項目 | 預設值 | 說明 |
|------|--------|------|
| `enabled` | `true` | 把 readiness 快照以 42 位元組的 0x05 封包送出（格式見[操作手冊第 6.8 節](OPERATION.zh-TW.md#sec6-8)）。`false` = 不送 0x05。 |
| `destination` | `auto` | IPv4 `位址:port`。`auto` = `aio_nav.yaml` 中 `output_udp` 的位址**與連接埠**：0x05 與 0x04 進入同一個 socket，接收端以訊息 ID 區分。只有車端希望 0x05 走另一個連接埠時才需要填寫位址。不接受主機名稱（避免在 5 Hz 的流程中查詢 DNS），也不可設為儀表板自己的接收位址（`nav.udp_bind`）。 |
| `message_id` | `5` | 0x05 專用於此封包（AIO NAV 只送 0x04）。 |
| `rate_hz` | `2.0` | 每秒封包數；狀態、動作或不可用原因一改變就立即送出。READY 之後仍持續發送。 |

維護頁面的 Overview 會顯示 readiness 快照、條件表、自動啟動狀態與封包計數（已送出、錯誤）。這裡只會顯示「傳送中」，不會顯示「已接收」：UDP 沒有回應確認。開啟 Wi-Fi 熱點時，連上的裝置也會收到副本（4.5a）。

### 4.2d `gnss_time`：以 GNSS 時間設定系統時鐘

Jetson 斷電後不會保留時間，野外也沒有 NTP。儀表板把 IMU 的 GNSS 時間戳記交給 chrony 當作時間來源（`install.sh` 設定的共用記憶體 refclock），讓系統時鐘、日誌與 AIO NAV 的時間一致。

| 項目 | 預設值 | 說明 |
|------|--------|------|
| `enabled` | `true` | 提供時間給 chrony，並在自動啟動前等待時鐘。 |
| `latency_ms` | `4.6` | 最快的 IMU 訊息比其時間戳記晚到的時間（與 NTP 比對 8 小時量得）。 |
| `shm_unit` | `2` | chrony 的 SHM 編號（`/etc/chrony/conf.d/aio-gnss.conf` 中的 `refclock SHM 2`）。 |
| `clock_tolerance_s` | `1.0` | 時鐘與 GNSS 時間相差在此範圍內即視為一致。 |
| `clock_wait_s` | `120.0` | 自動啟動最多等待時鐘這麼久（*Waiting for the system clock to match GNSS time*）；之後照樣啟動 AIO NAV，並記錄事件「System clock not corrected」。 |

### 4.2e `driver_watchdog`：IMU 沒有資料時重新啟動感測器驅動

| 項目 | 預設值 | 說明 |
|------|--------|------|
| `enabled` | `true` | 監看感測器驅動服務（只在即時模式；播放 bag 時 IMU 來自 bag）。 |
| `service` | `auto` | 具有 `user_unit` 的 `services` 項目。`auto` = `drivers` 項目（若它有 `user_unit`），否則為第一個有 `user_unit` 的項目。 |
| `stale_s` | `45.0` | 服務在執行但 IMU 這麼久沒有資料（或 systemd 已放棄它）：重新啟動。 |
| `retry_backoff_s` | `[60, 120, 300]` | 重新啟動沒有用時的等待時間，最後一個值會一直重複。 |

操作人員停掉驅動（維護頁面 → ROS 2）後，watchdog 不會再啟動它。每次重新啟動都會記錄在事件紀錄（*Sensor drivers restarted*）。

### 4.3 `services`：要監看（及重新啟動）的 systemd 服務

隨附的設定：

```yaml
services:
  aio_nav:   { label: AIO NAV, unit: aio-nav.service, process_pattern: '^[^ ]*lib/(aio_nav_ros|aio_core_nav)/aio_nav_node', launch: aio-nav }
  dso:       { label: DSO, process_pattern: '^[^ ]*lib/dso_ros/dso_live', launch: aio-nav-dso, optional: true }
  drivers:   { label: Sensor drivers, user_unit: openrtk330-basler-drivers.service, process_pattern: '^[^ ]*aceinna_openrtk330_driver_node', optional: true }
  camera:    { label: Camera driver, process_pattern: '^[^ ]*pylon_ros2_camera_wrapper' }
  dashboard: { label: Dashboard, unit: aio-dashboard.service }
```

相機驅動沒有自己的服務：它和 IMU／GNSS 驅動一起在 `drivers` 這個 user unit 裡執行。這裡沒有 LiDAR 項目；加裝 LiDAR 時一起加入（第 5 節）。

| 項目 | 說明 |
|------|------|
| （項目名稱） | 內部名稱，例如 `camera`。`devices.<名稱>.service` 與 `nav.service` 會用到它。 |
| `label` | 介面上顯示的名稱。 |
| `unit` | systemd 服務名稱（`systemctl status <unit>`）。 |
| `process_pattern` | 選填。若有程序的完整命令列符合這個正規表示式（`pgrep -f`），也視為正在執行。AIO NAV 使用這個設定，因此從 AIO Nav 桌面應用程式啟動也能偵測到。隨附的樣式以 `'^[^ ]*'` 開頭：程式路徑必須是命令列的第一個字，所以只是提到這個路徑的編輯器、`tail` 或 shell 不會被算進去。請保留引號。 |
| `restartable` | `true` 會在相機或 LiDAR 頁面加上 **Restart driver** 按鈕（需要 `unit` 或 `user_unit`）。系統的 `unit` 修改後請重新執行安裝程式（見第 2 節）：重新啟動要經過 sudo。`user_unit` 以 `systemctl --user` 重新啟動，不需要重新執行。 |
| `launch` | 導航套件 `install/<pkg>/lib/<pkg>/` 資料夾內的啟動程式名稱（`aio-nav`、`aio-nav-dso`；`aio_nav_ros` 有），否則用儀表板 `bin/` 內的（`aio_core_nav` 用 `aio-nav`），或絕對路徑。設定後儀表板可以啟動與停止這個程式，並用 `process_pattern` 找到它。程式以儀表板的使用者身分在獨立的 session 中執行，ROS 網域由 `aio_nav.yaml` 決定，不是儀表板的設定。輸出寫到 `logs/<name>.log`。儀表板服務使用 `KillMode=process`，所以重新啟動儀表板時 AIO NAV 不會被停掉。 |
| `optional` | `true` 代表這個程式停止時不算警告（DSO 使用）。 |
| `user_unit` | systemd **使用者**服務名稱（`systemctl --user`），例如 `openrtk330-basler-drivers.service`（相機與 IMU/GNSS 驅動）。設定後，維護頁面 **ROS 2** 會多一個 **Sensor drivers** 面板，可以 Start / Stop / Restart，方便播 bag 前先停掉即時驅動（否則即時與錄製的資料會混在一起）。以儀表板的使用者身分執行，不需要 sudo。Stop 與 Restart 需要確認；驅動服務啟動後約 15 秒才會開始發布資料。 |

裝置上不存在的服務會顯示 **Not installed**，不會產生警告，所以用不到的項目放著也沒關係。查詢實際的服務名稱：
```bash
systemctl list-units --type=service | grep -iE "camera|ouster|lidar|ros"
systemctl --user list-units --type=service   # user unit，以儀表板的使用者執行
```
只有這個檔案中列出的 `unit` 可以被重新啟動，網頁無法執行任何其他指令。

### 4.4 `devices`：相機與 LiDAR

隨附設定只有相機，位址已預先設定：

```yaml
devices:
  camera:
    label: Camera
    host: 192.168.116.82
    service: camera
    topic_group: camera
    preview: { kind: image, topic: auto, max_width: 960 }
```

LiDAR 以 `lidar` 項目加入（第 5 節）。

| 項目 | 說明 |
|------|------|
| （項目名稱） | `camera` 或 `lidar`，維護頁面正是依這兩個名稱提供頁面。 |
| `label` | 指示燈與頁面上顯示的名稱。 |
| `host` | 選填。感測器的 IP 位址，每隔 `network.ping_interval_s` 秒用 ping 檢查一次。留空 = 顯示 **Not set up**，不會 ping，也不會有警告。 |
| `service` | `services` 中哪一個項目是這個感測器的驅動程式。 |
| `topic_group` | `ros.topics` 中哪些項目屬於這個感測器（對應其 `group`）。 |
| `preview.kind` | 相機用 `image`，LiDAR 用 `pointcloud`。不需要即時畫面就省略 `preview`。 |
| `preview.topic` | **Live view** 顯示的 ROS topic。`auto` = 第一個 `CompressedImage` 或 `Image` topic（相機，會略過深度影像），或 `PointCloud2` topic（LiDAR）。也可以填入完整名稱，例如 `/ouster/points`。 |
| `preview.hint` | 選填。自動選擇時，topic 名稱最好包含的文字，例如 `color`。 |
| `preview.max_width` | 相機：未壓縮的影像會先縮小到這個寬度再傳送；壓縮影像則原樣傳送。 |
| `preview.max_points` | LiDAR：點雲會隨機抽樣到這個點數再傳給瀏覽器。 |

Live view 只在相機或 LiDAR 頁面開啟時才讀取 topic，離開頁面 10 秒後停止。

查詢感測器 IP 與 topic：
```bash
ros2 topic list -t                 # 列出 topic 與訊息型別
ros2 param get /ouster/os_driver sensor_hostname   # Ouster IP（節點名稱可能不同）
```

### 4.5 `network`：網路

| 項目 | 預設值 | 說明 |
|------|--------|------|
| `sensor_interface` | `auto` | 連接感測器網路的網路介面，例如 `eth0`。`auto` = 通往裝置 `host` 的介面，若沒有則使用預設路由的介面。其連線狀態顯示在 Maintenance > Network；未接上時會有提醒。可用 `ip -br link` 列出所有介面。 |
| `ping_interval_s` | `5` | 每次 ping 裝置 `host`（以及檢查網際網路）之間的秒數。 |
| `internet_check` | `["1.1.1.1:443", "8.8.8.8:443"]` | **網際網路**指示燈的檢查目標（`host:port`）：依序嘗試 TCP 連線，任一個連得上就顯示「已連線」（不傳送任何資料）。只接上網路線、或 Wi-Fi 沒有對外連線時顯示「未連線」。`[]` = 不檢查，顯示「未設定」。若所在網路封鎖這些位址，請改用該網路允許的伺服器。環境的「網路」（4.2a）也來自這項檢查。 |

### 4.5a `wifi`：設定頁與維護頁面的 Wi-Fi

產品頁面的**設定**頁（網路清單、密碼、連線）與**維護頁面 → Network → Wi-Fi** 都可以掃描並連線到網路，兩者使用相同的程式與規則。

| 項目 | 預設值 | 說明 |
|------|--------|------|
| `enabled` | `true` | 顯示 Wi-Fi 面板（NetworkManager 有管理 Wi-Fi 網卡時）。 |
| `interface` | `auto` | Wi-Fi 網卡；`auto` = 第一張。 |
| `connect_timeout_s` | `30` | 等待網路接受連線的時間。 |
| `ip_timeout_s` | `30` | 之後等待取得 IPv4 位址的時間。 |

規則：

- **只需設定一次，之後不需要 root**：`sudo deploy/install.sh --with-wifi` 會安裝一條 polkit 規則，只允許服務使用者管理 NetworkManager。沒有安裝時頁面會提示。此規則也讓該使用者能修改有線網路設定；但儀表板本身只會動到 Wi-Fi 設定。`uninstall.sh` 會移除此規則。
- **只能從有線連線操作**：只有當*您的瀏覽器*是透過乙太網路連到裝置（或直接在裝置上操作）時才接受變更。透過 Wi-Fi 或 VPN 連線的瀏覽器會被拒絕，因此變更絕不會切斷發出變更的頁面。
- **失敗會還原**：若新網路失敗（密碼錯誤、`ip_timeout_s` 內沒有取得位址），會刪除新建立的設定並恢復原本的 Wi-Fi。
- **使用中會先詢問**：導航為 Ready／Degraded 時，或車端輸出、網際網路路由（RTK 修正資料）經由 Wi-Fi 時，會先要求確認。
- 產品頁面的設定頁不需要密碼（由上面的有線連線規則保護）；維護頁面需要維護密碼。每次變更都會記錄在事件紀錄；Wi-Fi 密碼絕不會被記錄、顯示或回傳。
- 若失敗時裝置從未離開目前的網路，就不會斷線：頁面顯示「仍連線在 …」。
- **斷線**：連線中時兩個頁面都有「斷線」按鈕。已儲存的設定（含密碼）會保留，但 Wi-Fi 會維持未連線，直到再次選擇網路或裝置重新開機（`nmcli device disconnect`）。同樣適用有線連線規則與確認。

**熱點**（`wifi.hotspot`，安裝程式的 `hotspot` 部分）：在**維護頁面 → Network** 可以讓 Wi-Fi 自己成為一個網路，給手機和平板連線，而不是加入別的網路（同一個無線電無法兩者同時進行）。它是名為 `aio-hotspot` 的 NetworkManager 設定：一般 WPA2（不使用 WPA3 過渡模式，有些 iPhone 會看不到），每次上電都會比已儲存的網路優先啟動，直到在該頁面停止為止。手機開啟 `http://10.42.0.1:8080`。

| 項目 | 預設值 | 說明 |
|------|--------|------|
| `hotspot.enabled` | `auto` | `auto`：已安裝 `hotspot` 部分時提供。`true` 強制開啟；其他值則關閉。 |
| `hotspot.address` | `10.42.0.1/24` | 裝置在熱點上的位址；手機會取得這個網段的位址。 |
| `hotspot.band` | `bg` | `bg` = 2.4 GHz（所有手機都能連）；`a` = 5 GHz。 |
| `hotspot.allow_clients` | `true` | 把熱點網段加入 `access.allowed_clients`，讓手機能開啟頁面（只有該清單不是空的時候才有作用）。 |
| `hotspot.relay_udp` | `true` | 把 NAV（0x04）與狀態（0x05）封包的副本送給熱點上的裝置。維護頁面 → Network 的開關會覆蓋此值（保存在 `state/hotspot_relay.json`）。 |
| `hotspot.service` | `auto` | `auto`：有安裝系統熱點服務時就用它（見下）。`true`／`false` 強制指定。 |
| `hotspot.relay_port` | `9000` | 每台裝置上的 UDP 連接埠。 |

**與 Wi-Fi 並存的熱點（系統服務）。** RTL8852BE 可以同時連 Wi-Fi 又開熱點，但 NetworkManager 做不到。`aio_install` 有一個模組（`sudo bash install.sh <機型> hotspot`）：`aio-hotspot.service` 用 hostapd 在第二個介面（`ap0`）開熱點，並決定 Wi-Fi 何時連已儲存的網路。有安裝時，頁面改用它，不再使用上面的 NetworkManager 熱點；`hotspot.enabled`、`address`、`band` 不再使用（服務有自己的設定 `/etc/aio-hotspot/config.env`，預設位址 `192.168.77.1/24`）。

- 一個無線電、一個頻道：沒有 Wi-Fi 時熱點在 2.4 GHz；Wi-Fi 連上或離開網路時，熱點會停止，再到 Wi-Fi 的頻道重開（手機約離線 15 秒）。Wi-Fi 在雷達（DFS）頻道時沒有熱點：保留 Wi-Fi。
- **維護頁面 → Network** 顯示它的狀態（開啟時的頻道與裝置數、暫停的原因、或關閉）、名稱、密碼（登入後才顯示），以及手機能連到什麼：開發機（`deploy/install.sh --dev`）全權開放，其他只開使用者頁面。**Turn off** 重開機後仍維持關閉；**Save** 修改名稱或密碼（熱點會重新啟動）。
- 從頁面連 Wi-Fi 時，熱點會先讓路，連完再回來；**Disconnect** 也會告訴服務不要自動連回已儲存的網路，直到選了網路為止。
- 儀表板透過 `sudo -n aio-hotspot …` 控制它；模組的安裝程式只開放這幾個指令給儀表板的帳號。密碼走標準輸入，不出現在指令列。

- 熱點名稱在頁面上輸入（預設 `AIO-NAV`），密碼（8–63 個字元）也在每次啟動時輸入。密碼只存在 NetworkManager 設定中，不會出現在儀表板的檔案、日誌或頁面。
- **Start** 時若 Wi-Fi 正連在某個網路上會先詢問（會離開該網路）；熱點啟動失敗時會恢復原本的網路。**Stop** 時若有裝置連線會先詢問，之後 Wi-Fi 會自動加入範圍內已儲存的網路；停止後上電也不會再啟動。
- 啟動與停止需要維護密碼，且瀏覽器必須透過網路線連線（連在熱點上的手機無法關閉它）。使用者的設定頁會顯示熱點，但不能變更。
- 封包副本以 unicast 送給目前連線中的每台裝置，每 2 秒更新一次清單（車端的輸出不變）。0x05 副本需要開啟 `status_udp` 並有車端目的地。
- **封閉的網路：** NetworkManager 的熱點模式會開啟 IP 轉送，因此安裝程式會加入一個 dispatcher 腳本（`/etc/NetworkManager/dispatcher.d/50-aio-hotspot`），在熱點執行期間丟棄所有進出熱點的轉送封包（nftables，沒有 nft 時用 iptables）。熱點上的裝置只能連到本機，無法連到車端網路。
- 系統沒有 `dnsmasq`（套件 `dnsmasq-base`；NetworkManager 用它分配熱點的位址）或沒有 nft／iptables 時，安裝程式不會安裝熱點，並說明原因。

### 4.6 `system`：Jetson 系統狀態

| 項目 | 預設值 | 說明 |
|------|--------|------|
| `interval_s` | `2` | 讀取 CPU、GPU、記憶體、磁碟與溫度的間隔。 |
| `disk_paths` | `["/"]` | 要回報的磁碟；資料資料夾會自動加入。 |
| `disk_warn_percent` | `90` | 磁碟使用率（%）達到此值時，發出「Storage almost full」警告，總覽頁面的「**儲存空間**」步驟也變成琥珀色（「快滿了」；操作手冊第 3.2 節）。 |
| `temp_warn_c` | `85` | 溫度（°C）達到此值時，發出「Temperature high」警告。 |

### 4.7 `ros`：ROS 2 監看

隨附的節點與 topic：

```yaml
ros:
  enabled: true
  nodes: [/basler/pylon_ros2_camera_node, /openrtk330_driver]
  topics:
    - { name: /openrtk330/imu/data_raw, group: nav, label: INS IMU, expected_hz: 100 }
    - { name: /openrtk330/gnss/fix, group: nav, label: GNSS, expected_hz: 1 }
    - { name: auto, type: sensor_msgs/msg/CameraInfo,  group: camera, label: Camera, expected_hz: 20 }
```

AIO NAV 自己的資料經由 UDP 送到儀表板，所以 `/nav/odometry` 與 `/aio_nav_node` 不透過 ROS 監看。加裝 LiDAR 時，把它的 topic 以 group `lidar` 加入（第 5 節）。

| 項目 | 預設值 | 說明 |
|------|--------|------|
| `enabled` | `true` | `false` 會關閉 ROS 2 監看，topic 指示燈會顯示 Unknown。 |
| `mode` | `live`（內建：`null`） | 上電時使用的模式。安裝 replay 模組（4.12）時，可以在維護頁面 **Replay** 另外選擇（存在 `state/ros_mode.json`）。選擇了 `mode` 以外的模式只維持到下次上電，所以停在 Bag replay 的裝置下次上電會回到 `mode`。沒有 replay 模組時沒有模式切換，一律使用這個設定，所以產品機固定在 `live`。`null` 表示沿用服務的環境變數。 |
| `modes` | `live`：`aio_nav.yaml`；`bag`：`aio_nav_bag.yaml` | 每個模式對應一份 AIO NAV 設定檔（與一般的 `aio_nav.yaml` 同一個資料夾）。啟動 AIO NAV 與 DSO 時會把該檔案當參數，檔案裡的 `ros_domain_id` / `ros_localhost_only` 也會成為儀表板自己的 ROS 環境，所以三者一定一致。`use_sim_time` 也由該檔案決定。模式可另加 `domain_id` / `localhost_only` 覆蓋檔案的值。找不到設定檔的模式無法選取。切換會停止 AIO NAV 與 DSO 並重新啟動儀表板（幾秒鐘），之後需要再次啟動 AIO NAV。相機與 IMU 驅動不受影響。 |
| `isolation_restart` | `true`（內建：`false`） | 儀表板自己的 ROS 連線卡住時，自動重新啟動儀表板。曾經發生過：開機後儀表板比感測器驅動先啟動，之後一直沒有發現驅動，導致 IMU、相機與 GNSS 看起來都不見了。只有在感測器驅動程序**與儀表板在同一個 ROS domain 和 localhost 設定**下執行，但連續 `isolation_grace_s`（30 秒）都看不到任何其他節點時才會動作；驅動停止或在別的 domain 時不會動作；而且最多每 `isolation_cooldown_s`（600 秒）一次，所以不會形成重新啟動的迴圈。重新啟動會記錄在事件紀錄中。 |
| `sampling` | `enabled: true`（內建：`false`）、`period_s: 5`、`window_s: 1.5`、`above_hz: 30` | 降低高頻 topic 的 CPU 使用。被監看的 topic 若 `expected_hz` 大於等於 `above_hz`（例如 100 Hz 的 IMU），每 `period_s` 秒只聽 `window_s` 秒；ROS 2 頁面顯示的頻率與即時性是上一個視窗的結果，並標示 *sampled*。不啟用時，100 Hz 的 topic 每筆訊息都要在 Python 裡處理一次，約佔單一核心的 12%。**代價：**發布者還在但資料凍結時，*Stale* 最多晚 `period_s` 秒才顯示（不取樣時約 1 秒）；短於 `period_s` 的中斷可能看不到。topic 整個消失仍會立刻顯示 *Missing*。這只改變儀表板自己的訂閱，不影響 GNSS、視覺里程計監控、相機／LiDAR 預覽、驅動程式與 ROS 本身。 |
| `graph_interval_s` | `2` | 重新整理節點與 topic 清單的間隔。 |
| `rate_window_s` | `2` | 計算每個 topic 頻率所用的時間窗。 |
| `nodes` | `[]` | 必須存在的節點名稱（顯示於 ROS 2 頁面，缺少時會產生警告）。 |
| `topics` | `[]` | 要量測頻率與即時性的 topic（見下表）。 |

`topics` 中每個項目的欄位：

| 欄位 | 說明 |
|------|------|
| `name` | 完整的 topic 名稱，或用 `auto` 依 `type` 自動選擇。 |
| `type` | 訊息型別，使用 `auto` 時必填，例如 `sensor_msgs/msg/PointCloud2`。 |
| `hint` | 使用 `auto` 時，優先選擇名稱包含這段文字的 topic。 |
| `strict` | 使用 `auto` 時，`true` = **只**接受名稱包含 `hint` 的 topic。例如可避免「Ouster IMU」誤選到導航用的 IMU。 |
| `group` | `nav`、`camera` 或 `lidar`，把 topic 對應到感測器頁面與其診斷。 |
| `label` | 介面上顯示的名稱。 |
| `expected_hz` | 選填，預期頻率。低於一半時顯示 **Low rate**，也決定多快會被判定為 Stale。 |

Topic 狀態：

| 狀態 | 意義 | 是否警告 |
|------|------|----------|
| Active | 訊息以正常頻率到達 | 否 |
| Low rate | 頻率低於 `expected_hz` 的 50% | 是 |
| Stale | 有發布者，但超過 max(1 秒, 5 ÷ `expected_hz`) 沒有訊息；未設定頻率時為 3 秒 | 是 |
| Missing | 指定名稱的 topic 不存在或沒有發布者 | 是 |
| Not found | `auto` 找不到任何符合的 topic，通常代表沒有安裝這個感測器 | 否 |

監看使用 raw 訂閱，只計數、不解碼訊息。長時間監看請盡量選擇輕量的 topic（例如用 `camera_info` 而非 `image_raw`）。

### 4.7a `dso_watchdog`：維持 DSO 正常

```yaml
dso_watchdog:
  enabled: true
  topic: /dso/odometry
  service: dso
```

只處理 DSO，不會動 AIO NAV。狀態在維護頁面的 ROS 2，首頁沒有任何操作，每個動作都有事件紀錄。

* **里程計變成 NaN**（DSO 追蹤失敗）：**立刻**重新啟動 DSO。
* **DSO 沒有在跑、但應該要跑**（崩潰，或剛啟動就結束）：先等 `retry_s`（30 秒）再啟動，之後等待時間加倍，最多 `retry_max_s`（300 秒）；持續執行 `stay_up_s` 後重新計算。永不放棄。這次開機之前的啟動不算「應該要跑」。
* **DSO 用了太多記憶體**（RAM 加 swap 超過 `max_memory_mb`）：**立刻**重新啟動 DSO，避免失控的 DSO 把記憶體用完、讓整台機器卡死。
* 您主動停掉的 DSO 會保持停止。「應該在跑」是在儀表板啟動或停止 AIO NAV、DSO 時記錄的（`state/processes.json`），正在執行的 DSO 也視為需要。
* 如果 NaN 一直出現（`window_s` 內重新啟動 `fast_restarts` 次），之後的重新啟動也改成間隔 `retry_s`，避免畫面不好時一直反覆重新啟動。

| 設定 | 預設 | 說明 |
|-----|------|------|
| `enabled` | `true`（內建：`false`） | 開啟監控。 |
| `topic` | `/dso/odometry` | 要監看的 `nav_msgs/Odometry`。位置或速度中有任何 NaN 或無限大就算異常。 |
| `service` | `dso` | 要重新啟動或啟動的 `services` 項目（需設定 `launch`）。 |
| `bad_messages` | `1` | 連續幾筆 NaN 才重新啟動（1 = 立刻）。 |
| `cooldown_s` | `2` | 兩次 NaN 重新啟動的最短間隔。 |
| `settle_s` | `3` | 重新啟動後忽略里程計的時間。 |
| `retry_s` | `30` | DSO 沒在跑時第一次重試前的等待，以及 NaN 持續出現時的重新啟動間隔。 |
| `retry_max_s` | `300` | DSO 一直剛啟動就結束時，等待時間加倍到此上限。 |
| `stay_up_s` | `120` | 持續執行這麼久後，等待時間重新計算。 |
| `fast_restarts` / `window_s` | `3` / `60` | 見上方說明。 |
| `max_memory_mb` | `auto` | DSO 使用的記憶體（RAM 加 swap）超過這個值時，立刻重新啟動 DSO（不影響 AIO NAV）。`auto`：RAM 的 20%（16 GB 的 Orin NX 約 3.1 GB）；`0`：關閉。起因是 DSO 曾經保留每一張相機影像（約 25 MB/s），直到 RAM 與 swap 用完、整台機器卡死。 |

### 4.7b `gnss`:GNSS 燈號

```yaml
gnss:
  topic: /openrtk330/gnss/fix
  timeout_s: 3
```

GNSS 燈號顯示接收機的定位品質，來自 `NavSatFix.status.status`（已用一段實際行車紀錄核對）：**綠色**「RTK 固定解」（status 2，約 3 公分）、**琥珀色**「RTK 浮動解」（status 1，約 10 公分）、**紅色**「單點定位（SPP）」（status 0，約 10 公尺）。這個驅動也會送出*帶有*有效位置的 status -1（約 10 公分，出現在 RTK 浮動解期間的單一時刻），所以只要訊息有可用的位置（有限的經緯度與已知的共變異數），就不會是「無定位」（No signal）：status 沒有對應的種類時顯示「定位（類型不明）」（Fix (type unknown)），水平不確定度（1σ）優於 1 公尺時為琥珀色，否則為紅色。「無定位」表示沒有可用的位置：超過 `timeout_s` 沒收到訊息，或 status 沒有附位置；提示會說明是哪一種（例如 *no GNSS message for 3 h*，也就是接收機驅動完全沒有送資料）。這只是提示，不會影響 Ready。它和 Navigation 頁面的「GNSS」輔助燈不同，後者是顯示導航濾波器最近一秒有沒有使用 GNSS。

### 4.7c `gnss_diag`：GNSS / RTK 頁面

```yaml
gnss_diag:
  topic: /openrtk330/gnss/diagnostics
  timeout_s: 5
  history_s: 600
```

接收機驅動每秒發布一次自己的診斷資料：接收機的解與衛星、各衛星系統的訊號強度，以及 RTK 修正資料（NTRIP）的狀態。**維護頁面 → GNSS / RTK** 會顯示這些資料，並指出 RTK 問題最可能的原因。它的警告也會出現在 Diagnostics 頁面，修正資料中斷或恢復會記錄在事件紀錄。它不是 READY 的條件，但環境用它判斷這裡有沒有 RTK（第 4.2a 節）。

| 項目 | 預設值 | 說明 |
|------|--------|------|
| `topic` | `/openrtk330/gnss/diagnostics` | 接收機驅動的 `diagnostic_msgs/DiagnosticArray` topic。 |
| `timeout_s` | `5` | 超過這段時間沒有訊息時，頁面顯示 *no message on …*。 |
| `history_s` | `600` | 頁面保留幾秒的歷史（每秒一筆）。 |

這個頁面可能短暫與 GNSS 燈號（4.7b）不一致：燈號來自 `gnss.topic` 的 `NavSatFix`，這個頁面來自診斷資料。READY 與燈號使用的是 `NavSatFix`。

### 4.8 `data`：資料下載頁面

```yaml
data:
  roots: auto
```

`auto` 會提供 AIO NAV 的紀錄資料夾：若 `aio_nav.yaml` 的 `fusion_txt_path` 是絕對路徑，就用它所在的資料夾；否則使用導航套件 `install/` 旁邊的 `output/`。也可以自行列出資料夾：

```yaml
data:
  roots:
    - { id: logs,  name: AIO NAV logs, path: /home/jetson/aio_core_nav/output }
    - { id: bags,  name: ROS bags,     path: /home/jetson/bags }
```

| 欄位 | 說明 |
|------|------|
| `id` | 簡短且不重複的名稱，用於下載連結。 |
| `name` | 資料頁面上顯示的名稱。 |
| `path` | 要提供的資料夾。下載範圍無法超出這個資料夾。頁面為唯讀：無法上傳、刪除或重新命名檔案。 |

### 4.9 `events`：事件紀錄

| 項目 | 預設值 | 說明 |
|------|--------|------|
| `log_file` | `logs/events.jsonl` | 保存狀態變化、診斷與重新啟動紀錄的檔案，超過 5 MB 會輪替。 |
| `max_memory` | `500` | Diagnostics 頁面可顯示的最近事件數量。 |

### 4.10 `actions`：維護操作

| 項目 | 預設值 | 說明 |
|------|--------|------|
| `restart_timeout_s` | `30` | 驅動程式重新啟動超過這個時間會被回報為失敗。 |
| `diagnostic_timeout_s` | `15` | **Run diagnostic** 的逾時時間。 |
| `stop_grace_s` | `5` | 停止 AIO NAV 或 DSO 時先送 SIGTERM，這麼多秒後再送 SIGKILL。 |

### 4.11 `fake`：僅供展示／開發

| 項目 | 預設值 | 說明 |
|------|--------|------|
| `enabled` | `false` | `true` 會改用 `state_file` 中模擬的服務、網路與 ROS 資料，而不是真實資料。**實機上請維持 `false`。** |
| `state_file` | `dev/fake_state.json` | 模擬狀態檔，執行中也可以修改。 |

---

### 4.12 `modules`：選配模組

模組是不是每台機器都需要的獨立套件。只有 `replay` 是模組；安裝程式的其他選配部分（第 2 節「選配部分」）不是模組，這裡也沒有它們的項目。模組**預設不安裝**，要在安裝時加旗標；裝好之後預設啟用，可以在這裡用 `modules.<名稱>.enabled: false` 關閉。

```yaml
modules:
  replay:
    bag_roots: ["~", /media/jetson/data]
```

**`replay`**：Live／Bag replay 切換，以及維護頁面 **Replay** 的 bag 播放器（操作手冊第 4.6 節）。安裝：`sudo deploy/install.sh --user <使用者> --with-replay`。發行包只有在以 `tools/build_release.sh --with-replay` 建置時才包含它。沒有安裝時，機器固定以 Live 執行。

| 設定 | 預設 | 說明 |
|------|------|------|
| `enabled` | `true` | `false`：已安裝但隱藏這個模組（機器改為固定 Live）。 |
| `bag_roots` | `["~"]` | 搜尋 bag 的資料夾。含有 `metadata.yaml` 的資料夾就是一個 bag。`~` 是服務使用者的家目錄。只有在這裡找到的 bag 才能播放。 |
| `scan_depth` | `2` | 每個資料夾往下搜尋幾層。不會進入 bag 內部，也不會搜尋隱藏資料夾。 |
| `ros_setup` | `auto` | 執行 `ros2 bag play` 前要 source 的 `setup.bash`。`auto`：導航套件的 `install/setup.bash`（它也認得 AIO NAV 自己的訊息型別），找不到再用 `/opt/ros/<版本>/setup.bash`。 |
| `log_file` | `logs/bag_play.log` | 播放器的輸出（顯示在 *Player output*）。 |
| `stop_grace_s` | `5` | Stop 依序送出 SIGINT、SIGTERM、SIGKILL；這是送出 SIGINT 後等待的秒數。 |

播放狀態、常用設定與每個 bag 上次的設定存在 `state/bag_play.json` 與 `state/bag_presets.json`。

## 5. 常見操作

**修改相機的 IP 位址。** 在現有的 `devices` 區段中只修改 `host` 這一行：
```yaml
devices:
  camera:
    label: Camera
    host: 192.0.2.10
    ...
```

**加入 LiDAR。** 隨附設定沒有 LiDAR。在 `devices` 加入 `lidar` 項目，在 `services` 加入它的驅動，並把它的 topic 加進 `ros.topics`（要寫出整份清單，見第 3 節）：
```yaml
services:
  ...
  ouster:    { label: Ouster driver, unit: ouster.service, restartable: true }
devices:
  camera:
    ...
  lidar:
    label: LiDAR
    host: 192.0.2.20
    service: ouster
    topic_group: lidar
    preview: { kind: pointcloud, topic: auto, max_points: 30000 }
ros:
  topics:
    - ...                      # 隨附的項目
    - { name: auto, type: sensor_msgs/msg/PointCloud2, group: lidar, label: LiDAR points, hint: ouster }
```
系統服務設定 `restartable: true` 時，請重新執行 `sudo deploy/install.sh --user jetson`。

**在 Live view 顯示指定的相機串流。** 修改 `devices.camera` 中的 `preview` 這一行：
```yaml
    preview: { kind: image, topic: /camera/color/image_raw/compressed, max_width: 960 }
```

**使用自己的驅動程式服務名稱，讓重新啟動按鈕可以運作。** 修改 `services` 中該驅動的那一行：
```yaml
services:
  ouster: { label: Ouster driver, unit: ouster-driver.service, restartable: true }
```
接著重新執行 `sudo deploy/install.sh --user jetson`（`user_unit` 不需要）。

**預設三顆對準燈（粗對準、初始航向、精對準；英文介面為 Coarse alignment、Initial heading、Fine alignment）都亮才算 Ready。** 若要放寬，修改 `nav` 中的 `ready_requires` 這一行：
```yaml
nav:
  ready_requires: [alignment, heading_valid, fine_alignment]
```

**導航套件（aio_nav_ros / aio_core_nav）安裝在非預設位置。** 修改 `nav` 中的 `aio_nav_config` 這一行：
```yaml
nav:
  aio_nav_config: /data/aio_core_nav/install/aio_core_nav/share/aio_core_nav/config/aio_nav.yaml
```

任何修改之後：`sudo systemctl restart aio-dashboard`。

## 6. 問題排除

| 狀況 | 可能原因與解決方式 |
|------|------------------|
| 修改後沒有效果 | 改到的是 `~/web_monitor/config/dashboard.yaml` 而不是 `/opt/aio-dashboard/config/dashboard.yaml`，或忘了執行 `sudo systemctl restart aio-dashboard`。 |
| 修改後出現故障「Settings file has an error」 | YAML 語法錯誤：儀表板以上次正常的設定執行。執行 `aio-dashboard check`（第 3 節），修正後重新啟動。 |
| 故障「Settings with an invalid value: defaults used」 | 某個值的型別不對。`aio-dashboard check` 或 `journalctl -u aio-dashboard -n 40` 會指出是哪一項。 |
| 「Sending to」顯示錯誤的位址 | 這個位址來自 `aio_nav.yaml` 的 `output_udp`，不是這個設定檔（見 4.2）。 |
| Network 頁面顯示找不到 `aio_nav.yaml` | 將 `nav.aio_nav_config` 設為完整路徑（見第 5 節）。 |
| ROS 2 頁面顯示 rclpy 無法使用 | `/opt/ros/humble` 沒有安裝 ROS 2 Humble，服務無法載入 ROS 2。 |
| Live view 顯示「no PointCloud2 topic found」 | 沒有符合的 topic 正在發布。用 `ros2 topic list -t` 檢查，或設定 `preview.topic`。 |
| 相機／LiDAR 顯示「Not set up」 | 沒有設定 `host`。若不需要 ping 檢查，這是正常的。 |
| Restart driver 出現 sudo 錯誤 | 安裝後更改過系統服務的名稱，請重新執行安裝程式（見第 2 節）。 |
