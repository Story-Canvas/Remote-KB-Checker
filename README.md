# *Simple Administration PowerShell Scripts*


## Script: KB Checker (mass-remote)

**Description:**
A simple mass-remote KB Checking script for applied updates using a .txt file with listed machines via hostname or IP addresses.

**Customizable:**
```powershell
$ServerListPath = ".\serverlist.txt"
$KBToCheck = "KB5046612"
```
- .\serverlist.txt: Update serverlist.txt and list each host name or IP address within their own line (no header). Change .\serverlist.txt to it's proper location.

**Example:**
```plaintext
server01
server02
172.0.0.1
172.0.0.2
```
- KB5046612: Replace this with the KB you are wanting to check for.

---

**Output:**
- Uses Out-GridView to easily copy the results and paste into an excel worksheet. (Change this to a .csv output if preferred)
