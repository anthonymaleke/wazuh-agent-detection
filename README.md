<p align="center">
<img src="https://i.imgur.com/m0AfMLb.png" alt="Wazuh logo"/>
</p>

# wazuh-agent-detection

Part 3 of 3 in the Wazuh SIEM Lab on Azure. This repository adds a Windows Server VM, installs and enrolls the Wazuh agent, then generates two real detections: failed logons and file integrity monitoring changes.

Video walkthrough: [Full lab on YouTube](https://youtu.be/Sv7vw-rw3vo)

Previous part: `wazuh-install`

## What gets built

| Resource | Name | Notes |
| -------- | ---- | ----- |
| Virtual machine | `vm-win-agent` | Windows Server 2022 Datacenter: Azure Edition, `Standard_B2s` (2 vCPU), in `snet-lab` |
| RDP rule | 3389/tcp | Source restricted to my public IP |

Because both VMs share a subnet, the agent reaches the server over its private IP on ports 1514 and 1515 with no extra firewall rules.

## Steps performed

1. Deployed `vm-win-agent` into the same VNet and subnet as the Wazuh server and restricted RDP to my IP.
2. Checked the manager version on the server (`sudo /var/ossec/bin/wazuh-control info`). The agent must not be newer than the manager.
3. Installed the agent from an Administrator PowerShell session, pointing it at the server's private IP:

   ```
   Invoke-WebRequest -Uri https://packages.wazuh.com/4.x/windows/wazuh-agent-4.14.11-1.msi -OutFile wazuh-agent-4.14.11-1.msi
   msiexec.exe /i wazuh-agent-4.14.11-1.msi /q WAZUH_MANAGER="<SERVER_PRIVATE_IP>"
   ```

4. Started the service and confirmed it was running:

   ```
   Start-Service wazuhsvc
   Get-Service WazuhSvc
   ```

5. Confirmed the agent shows as Active in the dashboard. Agent files live in `C:\Program Files (x86)\ossec-agent`, and `ossec.log` there shows the connection to the manager.

## Detection 1: failed logons

Generated six bad logon attempts on the Windows VM:

```
1..6 | ForEach-Object { net use \\localhost\IPC$ /user:fakeuser WrongPassword123 2>$null }
```

Each attempt creates a Windows Security failed-logon event (ID 4625) that the agent forwards. In the dashboard, filtering by the agent `vm-win-agent` shows the logon failure alerts.

## Detection 2: file integrity monitoring

1. Created a test folder: `New-Item -ItemType Directory -Path C:\LabFIM`
2. Added this line inside the existing `<syscheck>` block of `ossec.conf`:

   ```
   <directories realtime="yes">C:\LabFIM</directories>
   ```

3. Restarted the agent: `Restart-Service WazuhSvc`
4. Created, modified, and deleted a file in the folder:

   ```
   Set-Content C:\LabFIM\test.txt "original"
   Add-Content C:\LabFIM\test.txt "modified"
   Remove-Item C:\LabFIM\test.txt
   ```

5. The File Integrity Monitoring module in the dashboard showed added, modified, and deleted events for the agent.

## Troubleshooting

| Symptom | Check |
| ------- | ----- |
| Agent download returns 403 | The file name in the URL is wrong or that version does not exist; use the same version as the manager |
| Agent shows Disconnected | `WAZUH_MANAGER` must be the server's private IP, both VMs in the same VNet, `wazuh-manager` active on the server |
| No FIM events | Confirm the `<directories>` line is inside `<syscheck>` and the agent was restarted |

## Cleanup

```
az group delete --name rg-wazuh-lab --yes --no-wait
```

This removes both VMs, disks, public IPs, the network, and the NSG. To keep the lab, deallocate both VMs instead.

## Go further

The official proof-of-concept guides cover brute-force detection, vulnerability detection, malware detection with VirusTotal, and more:
https://documentation.wazuh.com/current/proof-of-concept-guide/index.html
