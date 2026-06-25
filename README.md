# AD Learning Path 31 — Deploy Printers with Group Policy

## Objective
Publish and deploy a test print queue through Group Policy while applying current Point and Print security controls.

## Prerequisites
- Domain-joined print server or lab queue
- Approved signed driver
- User or computer test OU
- Group Policy Management

## Setup
1. Install a supported package-aware driver on the print server.
2. Create a TCP/IP printer port and shared queue.
3. Grant print access to the intended lab group.
4. Deploy the shared printer through Group Policy Preferences or Print Management.
5. Configure Point and Print restrictions according to current Microsoft guidance.
6. Test standard-user installation, printing, policy removal, and event logs.

```powershell
Add-PrinterPort -Name 'IP_10.10.10.50' -PrinterHostAddress '10.10.10.50'
Add-Printer -Name 'LAB-PRN01' -DriverName 'Approved Driver Name' `
    -PortName 'IP_10.10.10.50' -Shared -ShareName 'LAB-PRN01'
```

GPO printer path: `\\SRV01\LAB-PRN01`.

## Validation
```powershell
Get-Printer -ComputerName SRV01
Get-PrinterDriver -ComputerName SRV01
Get-PrinterPort -ComputerName SRV01
gpupdate.exe /force
Get-Printer
Get-WinEvent -LogName 'Microsoft-Windows-PrintService/Operational' -MaxEvents 50
```

## Evidence
Store driver version/source, queue and share properties, GPO deployment, client printer list, test-page result, PrintService events, standard-user result, troubleshooting, and final status under `evidence/`.

## Troubleshooting
- Driver prompt or failure: verify a signed package-aware driver and Point and Print policy.
- Queue appears but jobs fail: inspect port reachability, spooler state, and driver health.
- GPO does not apply: confirm user/computer side and OU scope.

## Security notes
Print drivers execute privileged code. Use trusted signed packages, patch print servers, minimize spooler exposure, and do not weaken security restrictions globally to fix one driver.

## Cleanup
Remove the GPO deployment, client connection, queue, port, and unused driver in that order.

## References
- Microsoft Learn: Deploy printers by Group Policy
- Microsoft Learn: Point and Print security

## Next activity
`AD-Learning-Path-32-Configure-Folder-Redirection`
