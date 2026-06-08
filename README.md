# Access-to-Blacklist-External-URL-Blocked-by-Firewall
This alert was triggered when a user attempted to access an external URL that is listed in the organization's blacklist or threat intelligence feeds. The firewall or proxy successfully blocked the outbound request, preventing the connection. Note: The blacklist only covers known threats. It does not guarantee protection against new or unknown malicious domains.

**ALERT** <br>
* datasource: firewall
* timestamp: 06/08/2026 11:08:40.219
* Action: blocked
* SourceIP: 10.20.2.17
* SourcePort: 34257
* DestinationIP: 67.199.248.11
* DestinationPort: 80
* URL: http://bit.ly/3sHkX3da12340
* Application: web-browsing
* Protocol: TCP
* Rule: Blocked Websites

  **STEP 1: I CONFIRM IF THE EVENT EXIST IN SLUNK. I RUN:** <br>
  index=main 10.20.2.17 <br>
<img width="762" height="243" alt="image" src="https://github.com/user-attachments/assets/835e7d7a-e98a-46d3-8e86-175b8fcb5ca3" />
<img width="763" height="267" alt="image" src="https://github.com/user-attachments/assets/62aff567-5fbe-4fc5-b0a8-ae0ada0b4122" />
* From the first SPL image above i discovered that at **timestamp: 06/08/2026 11:06:18.219**, user/source ip 10.20.2.17 successfully browsed URL:https://www.google.com/search?q=how+to+set+up+payroll+system+for+small+business
This appears to be normal web activity. <br>
Also likely user searched something related to settingup payroll for business.

*From the second SPL image above, i also discovered that at   **timestamp: 06/08/2026 11:08:40.219** same user/source_ip 10.20.2.17 attempted to click or access a shorten link    URL: http://bit.ly/3sHkX3da12340 but was blocked by firewall.

**STEP 2: I CHECKED IF OTHER SOURCE IP CLICKED THE LINK.** I RAN: <br>
index=main http://bit.ly/3sHkX3da12340 <br>
| table SourceIP <br>
<img width="960" height="218" alt="image" src="https://github.com/user-attachments/assets/cbe562d8-d171-4394-abdd-54f52d9653f5" />
The SPL image shows that only the sourceIP 10.20.1.17 attempted to click the link but was blocked by a firwall.

**STEP 3 INDICATOR OF COMPROMISE.** <br>
67.199.248.11: This is suspicious because it an external ip <br>
http://bit.ly/3sHkX3da12340: This ia suspicious becasue the link is a shortened link. It may likely indicate a malware, c2, or contain a virus downloadable file. 

**STEP 4 TRIAGE DECISION** <br>
* What happened?	User tried to access Bitly link <br>
* Is it real threat?	Unknown (suspicious indicator) <br>
* Impact?	Blocked by firewall, no compromise <br>
* Severity	Low <br>
* Result: Close or monitor
