## **Understanding Event IDs in Security Logs:**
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
