## 1. Wails Loader – Process Hierarchy & Microsoft Edge WebView2 Execution

Dynamic process inspection in Process Hacker reveals the Wails-based loader masquerading as Quant Trade Analytic Platform.exe (PID 2024). Upon execution, the parent binary spawns multiple msedgewebview2.exe child processes (e.g., PID 8460) with embedded browser arguments, a signature behavior of Go/Wails framework applications used to render a web-based decoy UI while executing loader logic in the background.

### Key Observations:

**Parent & Child Process Tree**:

**Parent: Quant Trade Analytic Platform.exe (PID 2024)**
**Child: msedgewebview2.exe (PID 8460, along with multiple worker instances in the process tree)**

**Command-Line Arguments**:

**"C:\Program Files (x86)\Microsoft\EdgeWebView\Application\158.0.4370.61\msedgewebview2.exe" --embedded-browser-webview=1 --webview-exe-name="Quant Trade Analytic Platform.exe" --webview-exe-version=1.0.1 --user-d.**

**Binary & Runtime Context**:

Legitimate signed Microsoft Edge WebView2 binary (v158.0.4370.61) invoked by the unsigned/masqueraded Wails host executable to display an embedded interface.

### Why This Matters:

**Framework & Decoy UI Fingerprinting**: Spawning msedgewebview2.exe with --embedded-browser-webview=1 and --webview-exe-name confirms the sample is built with the Wails framework and uses a trading-platform frontend as visual cover.
**Parent-Child Correlation**: Tracking msedgewebview2.exe instances spawned by unfamiliar binaries helps analysts isolate the true loader host process (Quant Trade Analytic Platform.exe).
**Living-off-the-Land / Trusted Runtime Abuse**: Leveraging legitimate Microsoft-signed Edge WebView2 components allows the loader to render realistic UI elements without bundling heavy browser binaries.

### Visual Reference:

![wails_loader_webview2](images/wails_loader_webview2_process.jpeg)


## 2. Wails Loader – Decoy UI ("Quant Trade Analytic Platform")

Dynamic execution analysis shows the Wails loader displaying a full-screen graphical interface titled Quant Trade Analytic Platform (AI Trading Analyst) inside its WebView2 window. The application presents a polished crypto and trading analytics terminal with demo market tickers, acting as a visual lure to appear legitimate while loader routines execute underneath.

### Key Observations:

**Decoy Application Theme**: Styled as a cryptocurrency and market intelligence desktop app ("Trade with an AI analyst by your side", featuring Live markets, AI forecasts, Research assistant, and News intelligence modules).
**Offline / Demo State Behavior**: Displays an Offline badge and warning banner ("No network connection... Everything shown is DEMO DATA and does not reflect the real market") alongside a Retry button and bottom ticker bar (DOGE, ADA, HYPE, LINK, AVAX, XLM, SUI, TON, BTC).
**Lure Purpose**: Provides a convincing, modern desktop frontend to distract the victim and mask malicious loading or staging activity.

### Why This Matters:

**Social Engineering & Trust Masking**: Crypto and trading lures are widely used in stealer/loader campaigns because targets in trading or finance communities expect specialized desktop tools.
**UI vs. Backend Separation**: Even when the frontend shows demo data or an offline banner, background threads or loader routines can still stage payloads, harvest data, or beacon to C2

### Visual Reference:

![wails_loader_quant_trade_decoy](images/wails_loader_quant_trade_decoy.jpeg)


## 3. Wails Loader – Legitimate Crypto Endpoints, svchost.exe DNS & Traffic Camouflage

Dynamic network monitoring in FakeNet-NG (HTTPListener443, DNS Server, and Diverter) captures outbound requests from Quant Trade Analytic Platform.exe (PID 2024) alongside DNS activity via svchost.exe (PID 2236) targeting legitimate crypto news and market data endpoints. Rather than acting as confirmed C2 servers, these requests to well-known platforms align with the application's trading UI and serve as realistic traffic noise or cover alongside background activity.

### Key Observations:

**Legitimate News & Market Requests (HTTPListener443)**:

**GET /feed HTTP/1.1 to Host: decrypt.co and GET /rss HTTP/1.1 to
Host: cointelegraph.com using
User-Agent: Mozilla/5.0 QuantAnalyst/1.0**

**GET /api/v3/coins/ethereum/market_chart?vs_currency=usd&days=1 HTTP/1.1 and GET /api/v3/coins/bitcoin/market_chart?vs_currency=usd&days=1 HTTP/1.1 to
Host: api.coingecko.com with Accept: application/json**

**svchost.exe DNS Resolution & Diverter Logs**:

**svchost.exe (PID 2236) issues a DNS query (UDP 192.168.155.128:53) for api.coingecko.com, while Quant Trade Analytic Platform.exe (PID 2024) initiates a TCP 192.0.2.123:443 connection captured by the HTTP listener**.

### Why This Matters:

**Traffic Camouflage & Background Noise: Legitimate API and RSS/feed requests to decrypt.co, cointelegraph.com, and api.coingecko.com blend malicious or loader behavior with expected crypto-terminal traffic**.
**Host & Service Correlation: Separating benign/cover requests to legitimate endpoints from true C2 infrastructure prevents false positives during network triage and threat hunting.**
**System DNS & Process Attribution: Correlating svchost.exe DNS queries with Quant Trade Analytic Platform.exe socket activity maps how name resolution and outbound HTTP requests occur across processes.**

### Visual Reference:

![wails_loader_fakenet_crypto](images/wails_loader_fakenet_crypto_traffic.jpeg)


## 4. Wails Loader – WebView2 Memory Strings (passwords.google.com, Importer & In-Memory Download Routines)

Dynamic memory string inspection of the child process msedgewebview2.exe (PID 8460) in Process Hacker surfaces resolved runtime strings tied to browser password-import components ([https://passwords.google.com](https://passwords.google.com), importPassword, LightningDataImporter) alongside in-memory download and temporary file-cleanup routines. Note that because msedgewebview2.exe embeds the Chromium/Edge engine, some importer strings belong to the underlying browser runtime, while the presence of [https://passwords.google.com](https://passwords.google.com) and in-memory download handlers warrants close correlation with loader activity.

### Key Observations:

**Password & Importer Strings in RAM (msedgewebview2.exe, PID 8460)**:

**[https://passwords.google.com](https://passwords.google.com) and importPassword – references to Google Password Manager and credential import routines**
**LightningExistingImporterRunningKey, ~LightningDataImporter, ..\..\chrome\browser\edge_lightnin..., Microsoft.Lightning.TempFileCleanu..., and lightning.temp_file_paths – Edge/Chromium browser data importer and temporary path structures**

**In-Memory Download & Staging Strings**:

**Start downloading to memory, sche..., OnMemoryDownloadCompleted, and memory download completed, recei... – routines handling payload or content downloads directly into memory**
**File download triggered, file type:, Start downloading file, File download COMPLETE, GUID:, Download origin accepted:, Download origin rejected:, and Start file cleanup – file download lifecycle and cleanup indicators**

### Why This Matters:

**Credential Targeting Context**: Identifying [https://passwords.google.com](https://passwords.google.com) and importPassword inside the Wails-spawned WebView2 process highlights potential exposure or targeting of saved browser credentials.
**In-Memory Staging Capability**: Strings such as Start downloading to memory and OnMemoryDownloadCompleted point to memory-resident download handling, a common technique in loaders to fetch secondary payloads without leaving obvious disk artifacts.
**Separating Engine Noise from Malicious Intent**: Because WebView2 shares Chromium/Edge code (edge_lightning importer modules), correlating these RAM strings with network and file-system telemetry is essential to distinguish built-in browser features from active stealer/loader execution.

### Visual Reference:

![wails_loader_webview2_memory](images/wails_loader_webview2_memory_strings.jpeg)


## 5. Wails Loader – WebView2 Memory Strings (Autofill, Payment Card, Token & SQLite Metadata)

Dynamic memory string inspection of msedgewebview2.exe (PID 8460) in Process Hacker reveals resolved strings associated with browser autofill databases, payment/loyalty card attributes, instrument tokens, and SQLite metadata queries (SELECT value FROM meta WHERE...). While many of these fields originate from Chromium/Edge's internal autofill and wallet schemas embedded in WebView2, their presence alongside tracking/marketing domains warrants careful verification against actual file-access and network telemetry.

### Key Observations:

**Autofill, Card & Token Schema Strings (msedgewebview2.exe, PID 8460)**:

**autofill.last_version_deduped, loyalty_card_number, instrument_token, instrument_id, card_art_url, and exp_month – autofill and payment/loyalty card metadata fields**
**SELECT value FROM meta WHERE..., entity_guid, record_type, attribute_type, attributes_read_only, issue_time, and customer_id – SQLite database query and schema identifiers used to store or read structured browser profile records**

**Embedded Tracking & Third-Party Service URLs in RAM**:

**builder-assets.unbounce.com/](https://builder-assets.unbounce.com/), [sptracking.getblueshift.com/](https://sptracking.getblueshift.com/), [prism-tracking.pacvue.com/](https://prism-tracking.pacvue.com/), [static-forms.klaviyo.com/](https://static-forms.klaviyo.com/), dsp-service.admatic.de/, and eu2-api.connectif.cloud/ – third-party analytics, form, and tracking endpoints present in WebView2 memory**

### Why This Matters:

**Autofill & Payment Data Exposure Context**: Seeing loyalty_card_number, instrument_token, exp_month, and SQLite meta queries in process memory highlights where sensitive autofill and payment attributes reside during browser/WebView2 execution.
**Distinguishing Runtime Engine Artifacts from Active Theft: Because msedgewebview2.exe includes Chromium's built-in autofill and wallet components, analysts must correlate these memory strings with file handles (such as Web Data or Login Data SQLite access) and outbound C2 traffic before confirming active card exfiltration.**
**Filtering Third-Party Noise: Identifying embedded marketing/analytics URLs (klaviyo.com, unbounce.com, getblueshift.com) prevents mistaking standard web/browser telemetry endpoints for dedicated C2 infrastructure.**

### Visual Reference:

![wails_loader_webview2_card_token](images/wails_loader_webview2_card_token_strings.jpeg)


## 6. Wails Loader – WebView2 Memory Strings (k3du6.localhost, Edge Password DB & Profile Metrics)

Dynamic memory string inspection of msedgewebview2.exe (PID 8460) in Process Hacker reveals an internal localhost origin ([http://k3du6.localhost/](http://k3du6.localhost/)), Edge password database indicators (edge_password_login_db_path_flip...), and profile-activity telemetry strings (profile.edge_user_with_non_zero...) alongside 32-character extension IDs. Together, these strings illustrate how the Wails-hosted WebView2 instance serves its embedded local frontend while exposing internal Chromium/Edge credential storage and profile tracking identifiers in RAM.

### Key Observations:

**Wails Localhost Asset Origin (msedgewebview2.exe, PID 8460)**:

**[http://k3du6.localhost/](http://k3du6.localhost/) – custom .localhost virtual host URL used by WebView2/Wails applications to serve bundled HTML, CSS, and JavaScript frontend assets locally without relying on external web hosting**.

**Edge Credential Database & Profile Activity Strings**:

**edge_password_login_db_path_flip... and edge_password_is_using_new_lo... – internal Edge references tied to the Login Data SQLite credential database path and password storage state**.
**profile.edge_user_with_non_zero... and account_tracker_service_last_up... – browser profile metrics and account-tracking indicators used to evaluate active, populated Edge user profiles rather than empty/default profiles.**

**Environment Paths, DRM & Extension Identifiers**:

**%userprofile%, %programfiles%, %programdata%, c:\program files, PolicyService is initialized for doma..., and PlayReady Content Decryption M... – system directory variables, enterprise policy checks, and media DRM module strings.**
**Multiple 32-character lowercase strings (eeobbhfgfagbcifofmgbdfoicabjdbkn, oarkkipbpaokgecfckkdkgaoaflipag, kpfehajjbbcifeehjgfgnabifkrmdad, ohckefnhegojcjcpbfpciadglkcohk) – Chromium/Edge extension/component IDs present in WebView2 memory**

### Why This Matters:

**Local Frontend Serving Mechanism**: Identifying [http://k3du6.localhost/](http://k3du6.localhost/) explains how the Wails loader renders the Quant Trade Analytic Platform decoy interface offline directly from embedded local resources rather than fetching the UI from a remote server.
**Credential Store & Active Profile Context**: References to edge_password_login_db_path_flip... and profile.edge_user_with_non_zero... highlight where browser password database paths and non-empty profile checks appear in memory—key targets for stealer/loader routines prioritizing active user profiles with stored credentials.
**Distinguishing Runtime Internals from Active File Access**: Because msedgewebview2.exe embeds Edge/Chromium libraries, correlating these RAM strings with Process Monitor file-system events (such as actual reads against %LocalAppData%\Microsoft\Edge\User Data\...\Login Data) confirms whether the loader actively accesses the database on disk.

### Visual Reference:

![wails_loader_webview2_localhost](images/wails_loader_webview2_localhost_edge_db.jpeg)


### Conclusion

Dynamic process, network, and memory analysis of the Wails-based loader (Quant Trade Analytic Platform.exe) shows how it pairs a legitimate Microsoft Edge WebView2 frontend and crypto-themed cover with traffic camouflage and memory-resident download/profile indicators. Correlating process hierarchy, network captures, and RAM strings allows analysts to separate Wails/WebView2 runtime behavior from malicious loader and data-targeting activity

### Summary of Findings

**WebView2 Process Hierarchy: Quant Trade Analytic Platform.exe (PID 2024) spawns msedgewebview2.exe child processes (such as PID 8460) with embedded WebView2 arguments to render its interface**.
**Decoy Trading UI: Displays a Quant Trade Analytic Platform (AI Trading Analyst) interface with crypto market modules and an offline demo banner to project legitimacy.**
**Crypto Traffic Camouflage: FakeNet-NG captures requests to decrypt.co, cointelegraph.com, and api.coingecko.com (using QuantAnalyst/1.0) alongside svchost.exe (PID 2236) DNS lookups, blending activity with expected trading traffic.**
**In-Memory Download & Credential/Profile Strings: Process Hacker memory scans of msedgewebview2.exe (PID 8460) reveal [http://k3du6.localhost/](http://k3du6.localhost/) virtual-host origin, Start downloading to memory / OnMemoryDownloadCompleted strings, and browser credential, card/autofill, and active Edge profile (profile.edge_user_with_non_zero...) references that require correlation with disk and network telemetry.**

### Overall Assessment

The Wails loader relies on a convincing trading terminal lure, Edge WebView2 hosting, and legitimate crypto news/market traffic to mask its execution while exposing in-memory download handlers and browser credential, payment, and active-profile strings. Because WebView2 carries built-in browser engine components, combining RAM string analysis with network captures and file/registry telemetry is essential to isolate active loader and data-access behavior from benign engine artifacts.

The analyzed Wails Loader sample is available on MalwareBazaar for those who wish to conduct their own analysis:

[Wails Loader Sample on MalwareBazaar](https://bazaar.abuse.ch/sample/da9b22e1a493b889c3cd4d55d0933cf394789b0a8acc4d94defe2af141ea6fc6)

**Tools Used:** "FakeNet-NG" , "Process Hacker"

