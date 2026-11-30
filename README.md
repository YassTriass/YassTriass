# Trias Nur Syahputra

I'm a Computer Science student at BINUS University (PPTI scholarship from BCA), training to become a SOC analyst. Most of my time goes into home labs where I simulate attacks, write detection rules, and investigate the alerts they raise. I also build backend services in Kotlin with Ktor, and automate my own chores with n8n.

<img src="./assets/terminal.svg" alt="Animated terminal: Trias tailing Wazuh alerts and triaging a brute-force attempt" width="100%" />

## Security labs

### Wazuh endpoint security lab
<!-- TODO: ganti jadi link setelah repo Wazuh dibuat: ### [Wazuh endpoint security lab](https://github.com/YassTriass/NAMA_REPO) -->

Malware scanning with YARA triggered through Active Response, custom detection rules, and a custom SCA policy. File integrity monitoring and vulnerability detection are on, and alerts are mapped to MITRE ATT&CK.

### [Home SIEM lab with Splunk](https://github.com/YassTriass/splunk-siem-lab)

A Windows host with Sysmon ships logs to Splunk through the Universal Forwarder. An alert fires on repeated failed logons (Event ID 4625).

<!-- Preview lab: simpan screenshot di folder assets/ lalu hapus tanda komentar di bawah -->
<!--
<p>
  <img src="./assets/splunk-4625-alert.png" alt="Splunk alert for multiple failed logons (Event ID 4625)" width="49%" />
  <img src="./assets/wazuh-mitre-dashboard.png" alt="Wazuh MITRE ATT&CK dashboard" width="49%" />
</p>
-->

## Projects

### Fridge food shelf-life predictor

A team project (private repo) that predicts how long food in the fridge stays safe to eat. I built the backend: the `/api/v1/foods` endpoints, shelf-life rules stored in the database, and the integration tests.

Built with Kotlin, Ktor, PostgreSQL and HikariCP.

### [Telegram money tracker](https://github.com/YassTriass/n8n-money-tracker)

Logs my spending from Telegram chat. Commands `/saldo`, `/anggaran` and `/laporan` show balance, budget and reports; it also sends budget alerts and a monthly summary. A local LLM reads the messages.

Built with n8n, Ollama, the Google Sheets API and the Telegram Bot API.

## Tools I've used in these labs and projects

- **Security:** Wazuh, Splunk, Sysmon, Windows Event Logs, YARA, MITRE ATT&CK
- **Languages:** Kotlin, Python, SQL, PowerShell
- **Backend:** Ktor, PostgreSQL, HikariCP, REST APIs, Postman
- **Data:** pandas, seaborn
- **Automation:** n8n, Ollama, Telegram Bot API, Google Sheets API
- **Infrastructure and notes:** Docker, Git, Ubuntu Server, Obsidian

## Contact

Email me at [nursyahputra542@gmail.com](mailto:nursyahputra542@gmail.com).
