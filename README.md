# Implementing and Testing HTTPS <br/>with the Apache Web Server

在 Apache Web Server 上實作與測試 HTTPS

<br/>

---------

<h2>Outline｜專題簡介</h2>

This project implements HTTPS on an Apache web server inside a six-node virtual network and evaluates it at both the functional and packet levels.

本專題在六節點的虛擬網路中，為 Apache Web Server 實作 HTTPS，並從功能面與封包層面進行驗證。

A private Certificate Authority (CA) issued a server certificate for Apache. The certificate was deployed with restricted key permissions, and a remote client was configured to resolve the server name and trust the private CA.

本實作由私有憑證授權中心 (CA) 為 Apache 簽發伺服器憑證，部署時限制私鑰權限，並讓遠端用戶端完成主機名稱解析、信任此私有 CA。

HTTP and HTTPS traffic crossing three routers was then captured with tcpdump and analysed in Wireshark, comparing what an observer can and cannot see, why the server private key could not decrypt the session, and which legacy cryptographic settings the environment still relies on.

接著以 tcpdump 擷取跨越三台路由器的 HTTP 與 HTTPS 流量，並在 Wireshark 中分析：觀察者能看到與看不到哪些資訊、為何伺服器私鑰無法解密該連線，以及此環境仍依賴哪些過時的密碼學設定。

<br/>

---------

<h2>Key Learning Outcomes｜主要學習成果</h2>

* Issue a server certificate from a private CA through a certificate signing request (CSR)<br/>
透過憑證簽署請求 (CSR)，由私有 CA 簽發伺服器憑證

* Deploy the certificate on Apache with mod_ssl and protect the server private key<br/>
使用 mod_ssl 在 Apache 上部署憑證，並保護伺服器私鑰

* Bind the server identity consistently across the certificate, Apache ServerName and client hostname resolution<br/>
讓伺服器身分在憑證、Apache ServerName 與用戶端主機名稱解析之間保持一致

* Establish client trust in a private CA and verify the certificate chain<br/>
讓用戶端信任私有 CA，並驗證憑證鏈

* Compare HTTP and HTTPS traffic at the packet level with tcpdump and Wireshark<br/>
使用 tcpdump 與 Wireshark 在封包層面比較 HTTP 與 HTTPS 流量

* Explain how forward secrecy prevents decryption with the server private key alone<br/>
說明前向保密如何讓僅持有伺服器私鑰也無法解密流量

* Identify legacy protocol and algorithm choices and assess their risk<br/>
辨識過時的協定與演算法，並評估其風險

<br/>

---------

<h2>Tools and Concepts Covered｜涵蓋工具與概念</h2>

| Category 分類 | Tools / Concepts 工具 / 概念 |
| ------------- | ---------------------------- |
| Web Server <br/>網頁伺服器 | Apache 2.2.22, mod_ssl |
| Public Key Infrastructure <br/>公開金鑰基礎架構 | OpenSSL 1.0.1, private CA, CSR, X.509 <br/>私有 CA、憑證簽署請求 |
| Identity Binding <br/>身分綁定 | Common Name (CN), ServerName, `/etc/hosts` <br/>通用名稱、伺服器名稱、主機名稱解析 |
| Client Trust <br/>用戶端信任 | `update-ca-certificates`, `openssl s_client` <br/>系統信任庫、憑證鏈驗證 |
| Access Testing <br/>存取測試 | Lynx |
| Packet Capture <br/>封包擷取 | tcpdump |
| Traffic Analysis <br/>流量分析 | Wireshark, Follow TCP Stream, Protocol Hierarchy <br/>追蹤 TCP 串流、協定階層統計 |
| Cryptographic Concepts <br/>密碼學概念 | TLS handshake, DHE, forward secrecy <br/>TLS 交握、短暫金鑰交換、前向保密 |
| Lab Environment <br/>實驗環境 | virtnet, VirtualBox |

<br/>

---------

<h2>Materials and Methods｜材料與方法</h2>

[Environment]

* Linux Debian 12 VM with VirtualBox nested VMs<br/>
帶有 VirtualBox 巢狀虛擬機的 Linux 虛擬機

* UniSQ Student VM Portal<br/>
UniSQ 學生用 VM

* virtnet Topology 102 (Ubuntu 12.04 nodes)<br/>
virtnet 拓撲 102

* Wireshark on the host machine for offline analysis<br/>
於主機上執行 Wireshark 進行離線分析

[Network Topology]

```mermaid
flowchart LR
    N1["node1<br/>Apache + CA<br/>192.168.1.100"] --- SW(("neta"))
    N2["node2<br/>192.168.1.200"] --- SW
    SW --- R1["node3 (R1)<br/>192.168.1.1 | 192.168.2.1"]
    R1 ---|netb| R2["node4 (R2)<br/>192.168.2.2 | 192.168.3.1"]
    R2 ---|netc| R3["node5 (R3)<br/>192.168.3.2 | 192.168.4.1"]
    R3 ---|netd| N6["node6<br/>Client (Lynx)<br/>192.168.4.100"]
```

* node1 hosts both the Apache web server and the private CA. This setup is kept deliberately, so that the risk of concentrating trust on an exposed host can be analysed in this project and in a follow-up audit project, <a href="https://github.com/AlmostNeverDone/GRC103">GRC103</a>. It is not a recommended production design<br/>
node1 同時擔任 Apache Web Server 與私有 CA。此配置為刻意保留，目的是在本專題與後續稽核專題 <a href="https://github.com/AlmostNeverDone/GRC103">GRC103</a> 中，分析將信任集中於對外主機的風險，並非建議的正式環境設計

* node6 acts as the remote client, three routing hops away from the server<br/>
node6 為遠端用戶端，與伺服器之間相隔三台路由器

[Tasks]

* Issue the Server Certificate<br/>
簽發伺服器憑證

* Deploy HTTPS on Apache<br/>
在 Apache 部署 HTTPS

* Configure Hostname Resolution and Client Trust<br/>
設定主機名稱解析與用戶端信任

* Analyse HTTP and HTTPS Traffic<br/>
分析 HTTP 與 HTTPS 流量

<br/>

---------

<h2>Practice｜實踐</h2>

<h3 align="center"><code>Part 1｜Private Certificate Authority</code></h3>

The private CA used in this project was built in a separate project: [Creating a Certificate Authority for Web Server Security](https://github.com/AlmostNeverDone/NS106). It covers the CA key pair, the self-signed root certificate, the OpenSSL CA directory structure and the signing policy.

本專題使用的私有 CA 已於另一個專題中建立：[建立用於 Web Server 安全性的憑證授權中心](https://github.com/AlmostNeverDone/NS106)，內容涵蓋 CA 金鑰、自簽根憑證、OpenSSL CA 目錄結構與簽署政策。

<br/>

<h3 align="center"><code>Part 2｜Server Certificate and Apache HTTPS</code></h3>

<p align="center">
<b>Task 1-1: Create the Server Certificate Signing Request<br/> (建立伺服器憑證簽署請求)</b><br/>
<img src="https://i.imgur.com/ejQkLuv.jpeg" height="80%" width="80%" alt="Create the Server Certificate Signing Request"/>
<br />
* Created a CSR from a separate server private key, with the lab domain as its Common Name.<br/>
以獨立的伺服器私鑰建立 CSR，並以實驗網域作為通用名稱 (CN)<br/>
<br />
<br />
<b>Task 1-2: Issue the Server Certificate with the Private CA<br/> (由私有 CA 簽發伺服器憑證)</b><br/>
<img src="https://i.imgur.com/s3HGXu0.jpeg" height="80%" width="80%" alt="Issue the Server Certificate with the Private CA"/>
<br />
* The CA signed the request, and the issued certificate shows the server as its subject, the CA as its issuer and a one-year validity period.<br/>
CA 簽署此請求，簽發的憑證顯示主體為伺服器、簽發者為 CA，有效期為一年<br/>
<br />
<br />
<b>Task 2: Install the Certificate and Restrict Private Key Access<br/> (安裝憑證並限制私鑰存取)</b><br/>
<img src="https://i.imgur.com/D94FOCc.jpeg" height="80%" width="80%" alt="Install the Certificate and Restrict Private Key Access"/>
<br />
* Restricted the server private key to its owner (<code>chmod 600</code>), so an ordinary user can no longer read it.<br/>
將伺服器私鑰限制為僅擁有者可存取，一般使用者已無法讀取<br/>
<br />
<br />
<b>Task 3-1: Bind the Server Name to the HTTPS Virtual Host<br/> (設定 HTTPS 虛擬主機的伺服器名稱)</b><br/>
<img src="https://i.imgur.com/knPkaCv.jpeg" height="80%" width="80%" alt="Bind the Server Name to the HTTPS Virtual Host"/>
<br />
* Set the Apache ServerName to match the Common Name in the server certificate.<br/>
將 Apache 的 ServerName 設定為與伺服器憑證的通用名稱一致<br/>
<br />
<br />
<b>Task 3-2: Point Apache to the Server Certificate and Private Key<br/> (指定 Apache 使用的伺服器憑證與私鑰)</b><br/>
<img src="https://i.imgur.com/7pKcAkU.jpeg" height="80%" width="80%" alt="Point Apache to the Server Certificate and Private Key"/>
<br />
* Replaced the default self-signed (snakeoil) files with the CA-issued certificate and its private key.<br/>
以 CA 簽發的憑證與對應私鑰，取代預設的自簽 (snakeoil) 憑證檔<br/>
<br />
<br />
<b>Task 4: Enable the HTTPS Site and Verify Listening Ports<br/> (啟用 HTTPS 站台並確認監聽連接埠)</b><br/>
<img src="https://i.imgur.com/boIlip4.jpeg" height="80%" width="80%" alt="Enable the HTTPS Site and Verify Listening Ports"/>
<br />
* After the configuration test passed, Apache listened on both port 80 (HTTP) and port 443 (HTTPS).<br/>
設定檢查通過後，Apache 同時監聽 80 埠 (HTTP) 與 443 埠 (HTTPS)<br/>
<br />
<br />
</p>

<h3 align="center"><code>Part 3｜Hostname Resolution and Client Trust</code></h3>

<p align="center">
<b>Task 5-1: Resolve the Server Hostname on the Client<br/> (在用戶端設定主機名稱解析)</b><br/>
<img src="https://i.imgur.com/D1ehtWr.jpeg" height="80%" width="80%" alt="Resolve the Server Hostname on the Client"/>
<br />
* Mapped the lab domain to the server IP in <code>/etc/hosts</code>, a simplified substitute for DNS in this lab.<br/>
在 <code>/etc/hosts</code> 中將實驗網域對應到伺服器 IP，作為本實驗中 DNS 的簡化替代<br/>
<br />
<br />
<b>Task 5-2: HTTPS Access Before Trusting the CA<br/> (信任 CA 前的 HTTPS 存取)</b><br/>
<img src="https://i.imgur.com/XfPfMyv.jpeg" height="80%" width="80%" alt="HTTPS Access Before Trusting the CA"/>
<br />
* Lynx raised an SSL certificate error, showing that the HTTPS service works but the client does not yet trust the private CA.<br/>
Lynx 顯示 SSL 憑證錯誤，代表 HTTPS 服務已運作，但用戶端尚未信任此私有 CA<br/>
<br />
<br />
<b>Task 6: Install the CA in the Client Trust Store and Verify the Chain<br/> (將 CA 加入用戶端信任庫並驗證憑證鏈)</b><br/>
<img src="https://i.imgur.com/hc5yMQd.jpeg" height="80%" width="80%" alt="Install the CA in the Client Trust Store and Verify the Chain"/>
<br />
* After the CA was added to the system trust store, OpenSSL returned "Verify return code: 0 (ok)" for the server certificate chain.<br/>
將 CA 加入系統信任庫後，OpenSSL 對伺服器憑證鏈回傳驗證成功 (0 ok)<br/>
<br />
<br />
</p>

<h3 align="center"><code>Part 4｜Traffic Analysis</code></h3>

<p align="center">
<b>Task 7-1: HTTP Plaintext TCP Stream<br/> (HTTP 明文 TCP 串流)</b><br/>
<img src="https://i.imgur.com/XsePwxt.jpeg" height="80%" width="80%" alt="HTTP Plaintext TCP Stream"/>
<br />
* The full HTTP request and response headers, including the server software version, were readable to anyone on the path.<br/>
完整的 HTTP 請求與回應標頭，包括伺服器軟體版本，對路徑上的任何人都清楚可見<br/>
<br />
<br />
<b>Task 7-2: HTTPS Encrypted TCP Stream<br/> (HTTPS 加密 TCP 串流)</b><br/>
<img src="https://i.imgur.com/vvTQp2A.jpeg" height="80%" width="80%" alt="HTTPS Encrypted TCP Stream"/>
<br />
* Application data became unreadable, but certificate fields such as the domain, organisation and location were still visible during the handshake.<br/>
應用層資料已無法閱讀，但交握過程中的網域、組織、地點等憑證欄位仍然可見<br/>
<br />
<br />
<b>Task 8-1: TLS Handshake Sequence<br/> (TLS 交握流程)</b><br/>
<img src="https://i.imgur.com/E4r12Sl.jpeg" height="80%" width="80%" alt="TLS Handshake Sequence"/>
<br />
* Client Hello, Server Hello with Certificate, Server Key Exchange, Client Key Exchange and Change Cipher Spec were followed by encrypted application data.<br/>
依序完成 Client Hello、Server Hello 與憑證、伺服器與用戶端金鑰交換、Change Cipher Spec，之後才傳送加密的應用資料<br/>
<br />
<br />
<b>Task 8-2: Negotiated TLS Version and Cipher Suite<br/> (協商的 TLS 版本與加密套件)</b><br/>
<img src="https://i.imgur.com/yFENECl.jpeg" height="80%" width="80%" alt="Negotiated TLS Version and Cipher Suite"/>
<br />
* The session used TLS 1.0 with TLS_DHE_RSA_WITH_AES_128_CBC_SHA, a protocol version that has since been deprecated.<br/>
此連線使用 TLS 1.0 與 TLS_DHE_RSA_WITH_AES_128_CBC_SHA，該協定版本現已被正式棄用<br/>
<br />
<br />
<b>Task 8-3: Server Certificate Signature Algorithm<br/> (伺服器憑證的簽章演算法)</b><br/>
<img src="https://i.imgur.com/w4mDk9a.jpeg" height="80%" width="80%" alt="Server Certificate Signature Algorithm"/>
<br />
* The certificate issued by the lab CA was signed with sha1WithRSAEncryption, a hash algorithm no longer accepted for publicly trusted certificates.<br/>
實驗 CA 簽發的憑證使用 sha1WithRSAEncryption 簽章，公開信任的憑證已不再接受此雜湊演算法<br/>
<br />
<br />
<b>Task 9: Decryption Attempt with the Server Private Key<br/> (以伺服器私鑰嘗試解密)</b><br/>
<img src="https://i.imgur.com/NzP0lca.jpeg" height="80%" width="80%" alt="Decryption Attempt with the Server Private Key"/>
<br />
* Loading the server private key into Wireshark did not decrypt the session, because the DHE key exchange provides forward secrecy.<br/>
將伺服器私鑰載入 Wireshark 仍無法解密此連線，因為 DHE 金鑰交換提供前向保密<br/>
<br />
* By contrast, the same method decrypted an RDP session in <a href="https://github.com/AlmostNeverDone/TA106">Decrypting RDP Connections</a>, because that session used RSA key exchange without forward secrecy.<br/>
相較之下，<a href="https://github.com/AlmostNeverDone/TA106">解密 RDP 連線</a>以相同方法成功解密 RDP 連線，因為該連線使用不具前向保密的 RSA 金鑰交換<br/>
<br />
<br />
<b>Task 10: Handshake After Trusting the CA<br/> (信任 CA 後的 TLS 交握)</b><br/>
<img src="https://i.imgur.com/ZfeDsuD.jpeg" height="80%" width="80%" alt="Handshake After Trusting the CA"/>
<br />
* The handshake after the client trusted the CA looked essentially the same as before, because trust is decided on the client, not on the wire.<br/>
用戶端信任 CA 後的交握，和信任前幾乎相同，因為是否信任是在用戶端判斷，而不是在網路傳輸中<br/>
<br />
<br />
</p>

---------

<h2>Results｜專題結論</h2>

This project deployed HTTPS on Apache using a certificate issued by a private CA, and confirmed that a remote client three routing hops away could reach the service over both HTTP and HTTPS. Trust was established by aligning the server identity across the certificate, the Apache ServerName and the client's hostname resolution, and by adding the CA to the client trust store.

本專題使用私有 CA 簽發的憑證，在 Apache 上部署 HTTPS，並確認相隔三台路由器的遠端用戶端能透過 HTTP 與 HTTPS 存取服務。信任的建立有兩個條件：伺服器身分在憑證、Apache ServerName 與用戶端主機名稱解析之間保持一致，以及將 CA 加入用戶端信任庫。

Packet analysis showed a clear difference between the two protocols. HTTP exposed complete requests and responses in plaintext, while HTTPS protected the application data and still revealed metadata such as the endpoints, TLS version and certificate fields. The server private key alone could not decrypt the captured session because of the DHE key exchange.

封包分析清楚呈現兩種協定的差異。HTTP 以明文暴露完整的請求與回應；HTTPS 雖然保護了應用層資料，仍會透露通訊端點、TLS 版本與憑證欄位等中繼資料。由於使用 DHE 金鑰交換，僅持有伺服器私鑰也無法解密擷取到的連線。

The analysis also showed that a working HTTPS service is not necessarily a secure one. The environment negotiated TLS 1.0 with a CBC cipher suite, and the lab CA signed certificates with SHA-1, both of which would be unacceptable in a modern deployment.

分析結果也顯示，能運作的 HTTPS 服務不等於安全的服務。此環境協商使用 TLS 1.0 與 CBC 加密套件，實驗 CA 也以 SHA-1 簽發憑證，這兩者在現代部署中都不可接受。

The follow-up internal audit project, [GRC103](https://github.com/AlmostNeverDone/GRC103), evaluates these findings against ISO/IEC 27001:2022 Annex A as reference criteria.

後續的內部稽核專題 [GRC103](https://github.com/AlmostNeverDone/GRC103)，以 ISO/IEC 27001:2022 附錄 A 為參考準則，評估這些發現事項。

<br />
<br />

---------

<h2>Security Insight｜安全洞察</h2>

HTTPS depends on several components agreeing on the same identity: the hostname the client requests, how that name is resolved, the Apache ServerName and the Common Name in the certificate. HTTP only needs a connection to succeed, while HTTPS also needs this chain of identity to hold. In this lab, the CA certificate and the server certificate even shared the same Common Name. It worked, but in practice a CA should carry its own distinct name so that the root of trust is never confused with the services it certifies.

HTTPS 依賴多個元件對同一個身分達成一致：用戶端請求的主機名稱、名稱的解析方式、Apache ServerName，以及憑證中的通用名稱。HTTP 只需要連線成功，HTTPS 則還需要這條身分鏈成立。本實驗中，CA 憑證與伺服器憑證甚至使用相同的通用名稱，雖然可以運作，但實務上 CA 應使用獨立的名稱，避免信任根源與其所認證的服務被混淆。

A functioning service is not necessarily a controlled risk. Loading the page in Lynx only proved that the system worked. It did not show whether the certificate chain, key protection or protocol choices were adequate. Assets also differ in the impact of a compromise: the CA private key can undermine every certificate it has issued, so it deserves far stronger protection than the web service it supports. In this project, the packet captures and the client-side verification result served as evidence of whether the controls were actually effective, which is what a risk-based review ultimately needs.

能運作的服務，不代表風險已受到控制。在 Lynx 中成功載入網頁，只證明系統可以運作，無法說明憑證鏈、金鑰保護與協定選擇是否足夠。不同資產遭入侵的影響也不相同：CA 私鑰一旦外洩，所有由它簽發的憑證都會失去可信度，因此它需要的保護應遠高於它所支援的網頁服務。本專題中，封包擷取與用戶端的驗證結果，就是用來證明控制措施是否真正有效的證據，而這正是以風險為基礎的檢視最終需要的東西。

Hosting the CA on the web server concentrates trust in a single exposed host. Public-facing applications are a common entry point for attackers ([MITRE ATT&CK T1190](https://attack.mitre.org/techniques/T1190/)), and once inside, attackers search for private key files such as `.pem` and `.key` ([T1552.004](https://attack.mitre.org/techniques/T1552/004/)). A compromise of node1 would expose not only the server key but also the CA key. The server key was restricted with `chmod 600`, but the CA key created in the earlier project still kept its default group-readable permissions. In production, the CA should be separated from external services, isolated by network segmentation and protected with strict file permissions.

將 CA 架設在網頁伺服器上，等於把信任集中在一台對外暴露的主機。對外服務是攻擊者常見的入侵點 ([MITRE ATT&CK T1190](https://attack.mitre.org/techniques/T1190/))，入侵後攻擊者也會搜尋 `.pem`、`.key` 等私鑰檔案 ([T1552.004](https://attack.mitre.org/techniques/T1552/004/))。一旦 node1 遭入侵，外洩的將不只是伺服器私鑰，還包括 CA 私鑰。本專題已用 `chmod 600` 限制伺服器私鑰，但前一個專題建立的 CA 私鑰仍維持預設的群組可讀權限。在正式環境中，CA 應與對外服務分離，透過網路分段隔離，並以嚴格的檔案權限保護。

Enabling encryption is not the same as being protected. TLS 1.0 has been formally deprecated ([RFC 8996](https://datatracker.ietf.org/doc/rfc8996/)), CBC cipher suites have known weaknesses, and SHA-1 is no longer accepted for signing publicly trusted certificates. These settings came from an older course environment, which reflects a common reality: organisations often run several generations of systems side by side. When I deployed email security solutions in enterprise environments, I often had to check compatibility across a dozen different mail server versions before a change was safe. Cryptographic controls under ISO/IEC 27001:2022 Annex A 8.24 should therefore be reviewed regularly, not treated as a one-time setting.

啟用加密不等於受到保護。TLS 1.0 已被正式棄用 ([RFC 8996](https://datatracker.ietf.org/doc/rfc8996/))，CBC 加密套件有已知弱點，公開信任的憑證也已不再接受 SHA-1 簽章。這些設定來自較舊的課程環境，反映出一個常見的現實：組織往往同時運行好幾代的系統。過去我在企業環境部署郵件防護方案時，經常需要確認十多個不同郵件伺服器版本的相容性，才能確保變更安全。因此，ISO/IEC 27001:2022 附錄 A 8.24 下的密碼學控制應定期檢視，而不是一次性的設定。

For a SOC analyst, encrypted traffic is both a protection and a limitation. Even without decryption, an analyst can still see the endpoints, ports, TLS version and certificate details, which is often enough to spot outdated protocols or suspicious certificates. Forward secrecy, however, means that holding the server key is not enough to inspect content, so visibility has to be planned in advance, for example through endpoint logging or managed TLS inspection. This lab also showed that CA trust cannot be judged from packets alone: the handshakes before and after trusting the CA looked almost identical, and the difference only appeared in the client-side verification result.

對 SOC 分析師而言，加密流量既是保護，也是限制。即使不解密，分析師仍能看到通訊端點、連接埠、TLS 版本與憑證細節，通常已足以發現過時的協定或可疑的憑證。然而，前向保密代表持有伺服器私鑰也無法檢視內容，因此可視性必須事先規劃，例如透過端點日誌或受控的 TLS 檢查。本實驗也顯示，僅憑封包無法判斷 CA 是否受信任：信任 CA 前後的交握幾乎相同，差異只出現在用戶端的驗證結果。

Cryptographic risk also changes over time. The CA/Browser Forum is shortening the maximum validity of publicly trusted TLS certificates in stages, which pushes organisations toward automated certificate lifecycle management. The DHE and RSA algorithms used here are also vulnerable to future quantum computers, and NIST has standardised post-quantum algorithms such as ML-KEM for key establishment. Long-term security therefore depends on crypto agility: the ability to inventory, reassess and replace cryptographic mechanisms as standards evolve.

密碼學風險也會隨時間改變。CA/Browser Forum 正分階段縮短公開信任 TLS 憑證的最長效期，推動組織走向自動化的憑證生命週期管理。本實驗使用的 DHE 與 RSA 演算法，也會受到未來量子電腦的威脅，NIST 已將 ML-KEM 等後量子演算法標準化，用於金鑰建立。因此，長期安全取決於密碼學敏捷性：隨著標準演進，能夠盤點、重新評估並替換密碼學機制的能力。

<br />
<br />

---------

<h2>Reference｜參考</h2>

* [UniSQ] [CSC6370 - Network Security Management](https://handbook-guide.unisq.edu.au/course/2026/CSC6370)<br/>
* [IETF] [RFC 8996: Deprecating TLS 1.0 and TLS 1.1](https://datatracker.ietf.org/doc/rfc8996/)<br/>
* [MITRE ATT&CK] [T1190: Exploit Public-Facing Application](https://attack.mitre.org/techniques/T1190/)<br/>
* [MITRE ATT&CK] [T1552.004: Unsecured Credentials: Private Keys](https://attack.mitre.org/techniques/T1552/004/)<br/>
* [CA/Browser Forum] [Baseline Requirements](https://cabforum.org/working-groups/server/baseline-requirements/requirements/)<br/>
* [NIST] [FIPS 203: Module-Lattice-Based Key-Encapsulation Mechanism Standard](https://csrc.nist.gov/pubs/fips/203/final)<br/>
* [Related Project] [Creating a Certificate Authority for Web Server Security](https://github.com/AlmostNeverDone/NS106)<br/>
* [Related Project] [Decrypting RDP Connections](https://github.com/AlmostNeverDone/TA106)<br/>
* [Related Project] [ISO 27001 Annex A Audit of a Legacy HTTPS Lab Environment with a Private CA](https://github.com/AlmostNeverDone/GRC103)<br/>
* [Related Project] [Certificate Management and Automation with OpenSSL and Bash](https://github.com/AlmostNeverDone/SN104)<br/>
<br/>
