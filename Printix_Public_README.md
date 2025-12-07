
# 🖨️ Printix Printer Installation & Network Troubleshooting Guide  
**Public Documentation — Safe for Portfolio/GitHub**

This documentation demonstrates how to deploy printers using **Printix**, verify correct network access, and troubleshoot typical printing issues in an enterprise environment.

---

## 🔐 1. Accessing Printix

1. Go to the **Printix Partner Portal**
2. Sign in using **Microsoft Authentication**
3. Select the correct **Tenant**
4. Use navigation tabs to manage:
- **Dashboard**
- **System Manager**
- **Printers**
- **Networks (for VLAN/Wi-Fi validation)**

---

## 🖨️ 2. Installing Printers using Printix Client

1. Launch the **Printix Client** on the workstation  
2. Allow the installation process to complete  
3. Navigate to **Printers**  
4. Search for the required printer  
5. Select the printer → click **Add**  
6. Confirm installation by printing a test page  

> If printers do not appear, refer to troubleshooting.

---

## 🌐 3. Verify Correct Wi-Fi / VLAN Connection

Printers **will not show** if the workstation is on the wrong network.

✔ LAN/Office Wi-Fi — printing allowed  
❌ Guest/Visitor Wi-Fi — printing restricted or blocked

Companies often map SSIDs to specific VLANs.  
If unsure, verify which Wi-Fi is assigned for printing using IT documentation.

---

## 🔍 4. Manually Add Printer via IP (If Printix Does Not Detect It)

Use this process when Printix cannot automatically install a printer.

1. Open **Settings → Bluetooth & Devices → Printers & Scanners**  
2. Select **Add Device → Add Manually**
3. Choose **Add printer using IP address or hostname**
4. Device Type: **IPP**
5. Enter printer IP address *(Use redacted format publicly: `192.168.x.x`)*  
6. Install driver → Print test page

---

## 🧪 5. Validate Successful Installation

- Printer appears in device list  
- Test page prints successfully  
- User confirms functionality

> Always test before closing a ticket.

---

## 🛠 Troubleshooting Reference

| Issue | Likely Cause | Solution |
|---|---|---|
| No printers showing | Wrong Wi-Fi/VLAN | Connect to LAN SSID |
| "No printers to add" | Printer not discovered | Retry or add via IP |
| Install fails | Driver or network issue | Reinstall/verify connectivity |
| Prints fail | Permissions/network | Restart Printix → Test page |
| Many printers listed | Confusion | Confirm correct location |

---

## 📄 Ticket Notes Example

```
Assisted user with Printix printer setup.
Verified correct Wi-Fi/VLAN.
Installed printer successfully.
Printed test page to confirm output.
User approved resolution.
```

---

## 💡 Why This is a Good Help Desk Skill Example

- Shows experience with endpoint support
- Demonstrates printer deployment and print server workflow
- Reflects ability to troubleshoot network-related print issues
- Displays clear documentation and ticket handling skills  

Useful for: **IT Help Desk • Desktop Support • System Support Tech**

