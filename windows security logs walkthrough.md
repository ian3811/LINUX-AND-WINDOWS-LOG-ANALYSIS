## LAB 1: **Understanding Event IDs in Security Logs:**
Some common **Event IDs** in **Windows Security Logs** that you will encounter include:
- **Event ID 4624**: Successful Logon.
- **Event ID 4625**: Failed Logon.
- **Event ID 4740**: Account Lockout.
- **Event ID 4732**: A user was added to a security-enabled local group.
- **Event ID 4672**: Special privileges assigned to a new logon (Privilege escalation).

- 
### **Step 1: Simulate a Failed Login Attempt**
1. Create a test user name "tony stark" on Windows server machine.<img width="1920" height="892" alt="VirtualBox_domain controller_02_12_2026_15_23_59" src="https://github.com/user-attachments/assets/f2a20894-99b3-4f5e-9f5d-05557e18a242" />

2. Simulate a failed account access using this command
   Open **PowerShell** and enter an invalid username and password. You can do this by using the following command:
   ```cmd
   net use \\127.0.0.1\IPC$ /user:tonystark WrongPassword
   ```
   Here:
   
| Command Part           | Explanation                                                                                   |
|------------------------|-----------------------------------------------------------------------------------------------|
| `net use`              | A command used to connect to shared resources (like network shares or printers).              |
| `\\127.0.0.1\IPC$`     | A special hidden administrative share called `IPC$` on your local machine (127.0.0.1 = localhost). `IPC$` is used for inter-process communication, especially for authentication purposes. |
| `/user:tonystark`       | Specifies the username to use for authentication (in this case, `tonystark`).                 |
| `WrongPassword`        | The password you're trying to authenticate with — which is intentionally incorrect.           |

<img width="1920" height="892" alt="powershell" src="https://github.com/user-attachments/assets/f3878ad3-97a2-4039-b6f4-d8379a3e33a0" />



### **Step 2: Detect the Log in Windows Event Viewer**
1. In the **Event Viewer**, navigate to:  
   `Windows Logs → Security`
2.  After the failed login, go back to Event Viewer.
3. Filter the Security Logs for Event ID 4625 (Failed Logon).
4.. Look for entries that correspond to the failed login attempt.
5. Take a screenshot of the event details, including:
   - Failed Login Attempt Details
   - User Name
   - Logon Type
   - Source Network Address
   - <img width="1920" height="892" alt="event viewer" src="https://github.com/user-attachments/assets/1abe7754-5ca7-4282-b9fa-ad1c143ff774" />

   # LAB 2: Log Analysis Basics: Windows PowerShell Logs
   how to explore and analyze PowerShell logs to detect suspicious or malicious PowerShell commands that could indicate an attack or compromise.
### **Requirements:**
- **System:** Windows 10/11 or Windows Server 2019/2022
- **Tools:**
  - **Windows Event Viewer** (pre-installed)
  - **PowerShell (Pre-installed on Windows)**
  - **Administrative Privileges** (required for enabling logs)

---

## **Preparation:**
Before proceeding, make sure PowerShell script block logging is enabled on your system:(THIS ALLOWS us to see the powershell commands executed)

1. Press `Win + R`, type `gpedit.msc`, and press Enter to open the **Group Policy Editor**.
2. Navigate to:
`Computer Configuration > Administrative Templates > Windows Components > Windows PowerShell`
3. Turn on **Module Logging**, **Script Block Logging**, and **Script Execution**.
4. Apply the settings and close the Group Policy Editor.
5. 
<img width="1920" height="892" alt="VirtualBox_domain controller_03_12_2026_03_35_41" src="https://github.com/user-attachments/assets/3cdeb719-7401-4272-937f-74e9442a7213" />
## **What are Windows PowerShell Logs?**
PowerShell logs contain information about PowerShell script executions, including details about the commands that were run, the processes that invoked them, and the user who executed them. These logs can be used to detect potential misuse of PowerShell, including post-exploitation techniques often used by attackers.

### **Key PowerShell Logs to Monitor:**
- **Event ID 4104**: Script block logging, capturing the PowerShell commands executed.
- **Event ID 4103**: Command invocation with parameter binding (detailed command execution).
- **Event ID 4698**: PowerShell Module Logging for the execution of specific modules.
- **Event ID 4101**: Execution of PowerShell commands through command-line arguments.

---

## **Lab Task: Explore and Analyze Windows PowerShell Logs**


### **Step 1: Generate PowerShell Logs**
1. Open **PowerShell** as Administrator.
2. Run the following PowerShell command to generate a log entry:
```powershell
Start-Process "notepad.exe" -ArgumentList "C:\Windows\System32\drivers\etc\hosts"
```
This command
-  Starts a new process using the Start-Process cmdlet.
-  Specifies "notepad.exe" as the program to launch.
-  Passes "C:\Windows\System32\drivers\etc\hosts" as an argument to Notepad.
-  As a result, Notepad opens the hosts file directly.
-  <img width="1920" height="892" alt="notepad" src="https://github.com/user-attachments/assets/97c40816-dafa-4cba-8ac7-2f12f0fd9a37" />



### **Step 2: Visualize the events**

1. After running the command, go back to Event Viewer and navigate to:

`Applications and Services Logs → Microsoft → Windows → PowerShell → Operational`

4. Look for Event ID 4103 in the logs (this will show script block logging for the PowerShell command you executed).
5. Take a screenshot of the event details, including:
 - PowerShell command that was executed
 - User who ran the command
 - Timestamp of the execution
 - <img width="1920" height="892" alt="powershell log" src="https://github.com/user-attachments/assets/b1c10e00-85b2-4179-a8f9-82fa8357555e" />

  

### **Step 3: Why Is This Important for Blue Teams?**
This log can be used to detect malicious PowerShell usage, such as:
- LOLBAS (Living Off The Land Binaries) like using Start-Process or Invoke-WebRequest
- Loading payloads or obfuscated PowerShell commands
- Persistence via PowerShell commands in startup or tasks

Example of LOLBAS Tools
These are legitimate Windows tools that attackers often abuse for stealthy malicious actions.

| 🛠️ Tool             | 📌 Path                                             | 🚩 Abuse Technique                                       |
|---------------------|-----------------------------------------------------|----------------------------------------------------------|
| **powershell.exe**  | `C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe` | Execute payloads, download malware, bypass AV |
| **certutil.exe**    | `C:\Windows\System32\certutil.exe`                  | Download files using: `certutil -urlcache -f`            |
| **mshta.exe**       | `C:\Windows\System32\mshta.exe`                     | Execute malicious HTML apps or remote scripts            |
| **regsvr32.exe**    | `C:\Windows\System32\regsvr32.exe`                  | Load and execute remote/local DLLs                       |
| **rundll32.exe**    | `C:\Windows\System32\rundll32.exe`                  | Execute DLLs or scripts to evade detection               |
| **wmic.exe**        | `C:\Windows\System32\wbem\wmic.exe`                 | Execute commands, gather system info                     |
| **bitsadmin.exe**   | `C:\Windows\System32\bitsadmin.exe`                 | Download/upload files silently                           |
| **msbuild.exe**     | `C:\Windows\Microsoft.NET\Framework\v4.0.30319\msbuild.exe` | Execute malicious C# code in project files  |
| **installutil.exe** | `C:\Windows\Microsoft.NET\Framework\v4.0.30319\installutil.exe` | Run code during .NET assembly install   |
| **schtasks.exe**    | `C:\Windows\System32\schtasks.exe`                  | Create scheduled tasks for persistence                   |

## LAB 3 :Sysmon vs Security Log

Sysmon is a free tool from the Microsoft Sysinternals suite that became a de facto standard for advanced monitoring in addition to the default system logs. For this task, we'll jump right into analyzing Sysmon logs but you can learn more about this great tool in another TryHackMe room.

So, if I were to choose between enabling the basic, noisy 4688 event ID or spending some time installing Sysmon to receive more powerful and flexible logs, I would proceed with Sysmon, and you are encouraged to do the same! Once installed, Sysmon logs are found in Event Viewer under Applications & Services -> Microsoft -> Windows -> Sysmon -> Operational.


<img width="1893" height="654" alt="image" src="https://github.com/user-attachments/assets/6382e024-bfcc-4a87-8e8d-592263ecfae8" />

## **Sysmon Event ID 1 in Action**

As you can see on the screenshot above, event ID 1 has a lot of different fields, the most important of which can be grouped as:

**Process Info**: Context of the launched process, including its PID, path (image), and command line
 
**Parent Info**: Context of the parent process, very useful to build a process tree or an attack chain

**Binary Info**: Process hash, signature, and PE metadata. You will need it for more advanced rooms

**User Context**: A user running the process and, most importantly, Logon ID - same as in the Security logs

Since almost any attack works on the endpoint level and requires at least some process to be launched to breach the system or exfiltrate the data from it, process monitoring is the most important log source for any SOC team. 

 Sysmon can provide much more than just process creation events. It can log file and registry changes, network connections, DNS queries, and many other crucial events. Furthermore, you can configure what to log and what to skip, unlike with the default logs

## Event id

**11 / 13** (File Create / Registry Value Set) = Detect files dropped by malware or its changes to the registry (e.g. for persistence) 

**3 / 22** (Network Connection / DNS Query)  = Detect traffic from untrusted processes or to known malicious destinations

**15** = captures the URL (HostUrl / ReferrerUrl) where a suspicious payload was downloaded from

<img width="1430" height="320" alt="678ecc92c80aa206339f0f23-1747598427278" src="https://github.com/user-attachments/assets/3c419b8d-26b9-41c7-819f-1984cab1101a" />

Take a look at the screenshot above - although every event ID has its own purpose, the fields highlighted in orange follow the same structure. Also, note that some critical fields, like Logon ID or parent process info, are missing. The logic here is that you use the ProcessId field to find the corresponding event ID 1 (Process Creation) and get the full context there.

## **Usage of Sysmon Events**

Although process creation events provide enough context to detect common breach scenarios, additional logs can be vital to reconstruct the full attack chain and ensure nothing is missed. For example, you need network logs to identify where the data was exfiltrated to, and registry change logs to check which system configuration was modified by threat actors.

## LAB 4: Linux Logging for SOC

Most Linux logs are located in the /var/log folder,

<img width="1920" height="892" alt="var logs" src="https://github.com/user-attachments/assets/e7c24971-6bd4-49e0-b87d-d315c04b242f" />


ou will see thousands of events when reading the syslog file on the attached VM, but only a few are useful for SOC. That's why you must filter logs and narrow down your search as much as possible. For example, you can use the "grep" command to filter for the "CRON" keyword and see only the cronjob logs:

**NOTE** using grep -i  makes the search case-sensitive and detailed so that it ignores letter casing hence (Matches warning, Warning, WARNING, etc.)
**NOTE** using grep -E  to match multiple terms (|): e.g  grep -E "failed|denied|invalid" /var/log/auth.log (Matches any line containing failed, denied, or invalid.)

<img width="1920" height="892" alt="cron" src="https://github.com/user-attachments/assets/066a5295-2660-4901-bbb3-22d53d361cf6" />

## Authentication Logs

The first and often the most useful log file you want to monitor is /var/log/auth.log

<img width="1138" height="253" alt="678ecc92c80aa206339f0f23-1755091674006" src="https://github.com/user-attachments/assets/b8e8c80d-feaa-4d1a-bf7c-4e13ae18c806" />


Example of two failed and one successful SSH logins:
<img width="1764" height="241" alt="Screenshot 2026-12-06 183229" src="https://github.com/user-attachments/assets/dd24a9a0-7c5d-40be-a6ef-1ac2f60c0f5f" />

You can also use the same log file to detect user management events. This is easy if you know basic Linux commands: If useradd is a command to add new users, just look for a "useradd" keyword to see user creation events! Below is an example of what you can see in the logs: password change, user deletion, and then privileged user creation.

<img width="1761" height="293" alt="Screenshot 2026-12-06 184053" src="https://github.com/user-attachments/assets/880425e1-c4a8-47e9-8a01-6c61c9825ab5" />

Lastly, depending on system configuration and installed packages, you may encounter interesting or unexpected events. For example, you may find commands launched with sudo, which can help track malicious actions. In the example below, the "ubuntu" user used sudo to stop EDR, read firewall state, and finally access root via "sudo su":

<img width="1767" height="207" alt="Screenshot 2026-12-06 184227" src="https://github.com/user-attachments/assets/392bc651-5ed5-49d8-8b1c-f5da4f3e03c7" />



 
