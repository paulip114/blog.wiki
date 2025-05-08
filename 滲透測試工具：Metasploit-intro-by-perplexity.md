Metasploit 是一款開源且廣泛使用的滲透測試框架，由 Rapid7 公司開發與維護，主要用於幫助安全專業人員識別系統漏洞、驗證安全防護效果，並進行滲透測試與漏洞利用[[3](https://www.cnblogs.com/LyShark/p/17516082.html)][[7](https://www.cnblogs.com/snad/p/17797304.html)][[9](https://ithelp.ithome.com.tw/m/articles/10354147)]。

## 主要特色與功能

- **模組化架構**：Metasploit 允許使用者自由組合攻擊代碼（Exploit）與有效負載（Payload），可根據目標系統的作業系統版本與服務配置，靈活選擇合適的攻擊模組[[1](https://zh.wikipedia.org/zh-tw/Metasploit)][[3](https://www.cnblogs.com/LyShark/p/17516082.html)]。
- **多種模組類型**：
  - **Exploit 模組**：用於利用已知漏洞，嘗試在目標系統執行攻擊代碼，取得系統控制權。
  - **Payload 模組**：攻擊成功後執行的程式碼，例如 Meterpreter 提供豐富的遠端控制功能。
  - **Auxiliary 模組**：輔助功能，如掃描、嗅探、指紋識別等，不直接產生 shell，協助情報收集。
  - **Post-Exploitation 模組**：攻擊後的維持控制、橫向移動等操作[[3](https://www.cnblogs.com/LyShark/p/17516082.html)][[7](https://www.cnblogs.com/snad/p/17797304.html)][[9](https://ithelp.ithome.com.tw/m/articles/10354147)]。
- **跨平台支援**：可運行於 Windows、Linux、MacOS 等多種作業系統，並支持多種硬體架構[[3](https://www.cnblogs.com/LyShark/p/17516082.html)][[7](https://www.cnblogs.com/snad/p/17797304.html)]。
- **整合弱點掃描**：可匯入如 Nessus、Nexpose 等弱點掃描工具的資料，精準匹配漏洞與攻擊模組，提升攻擊效率[[1](https://zh.wikipedia.org/zh-tw/Metasploit)][[8](https://hackercat.org/ithelp/ithelp-2019-day16-metasploit)]。
- **多種使用者介面**：
  - **msfconsole**：命令列介面，是最常用的操作介面。
  - **msfvenom**：用於生成多種格式的攻擊載荷。
  - **Armitage** 和 **Cobalt Strike**：圖形化介面工具，方便紅隊協作與管理[[1](https://zh.wikipedia.org/zh-tw/Metasploit)][[5](https://blog.csdn.net/h1008685/article/details/137371725)][[6](https://pt-note.coderbridge.io/2023/09/22/oscp-6-metasploit-and-PortForwarding/)]。

## 使用場景

Metasploit 常用於滲透測試過程中的漏洞利用階段，安全人員透過它模擬真實攻擊，檢驗系統防禦能力，並協助修補安全弱點。它也被部分攻擊者用於非法入侵，但其主要目的是促進資訊安全的提升[[4](https://emaeshuang.gitbooks.io/hackertool-in-action/jiben_jie_shao_m_md.html)][[9](https://ithelp.ithome.com.tw/m/articles/10354147)]。

總結來說，Metasploit 是一個功能強大且靈活的滲透測試框架，集成了漏洞掃描、攻擊利用、後滲透控制等多種功能，是資安專業人員不可或缺的工具之一[[3](https://www.cnblogs.com/LyShark/p/17516082.html)][[7](https://www.cnblogs.com/snad/p/17797304.html)][[9](https://ithelp.ithome.com.tw/m/articles/10354147)]。

Citations:
[1] https://zh.wikipedia.org/zh-tw/Metasploit
[2] https://ithelp.ithome.com.tw/articles/10302923
[3] https://www.cnblogs.com/LyShark/p/17516082.html
[4] https://emaeshuang.gitbooks.io/hackertool-in-action/jiben_jie_shao_m_md.html
[5] https://blog.csdn.net/h1008685/article/details/137371725
[6] https://pt-note.coderbridge.io/2023/09/22/oscp-6-metasploit-and-PortForwarding/
[7] https://www.cnblogs.com/snad/p/17797304.html
[8] https://hackercat.org/ithelp/ithelp-2019-day16-metasploit
[9] https://ithelp.ithome.com.tw/m/articles/10354147

---
來自 Perplexity 的回答: [pplx.ai/share](https://www.perplexity.ai/search/pplx.ai/share)