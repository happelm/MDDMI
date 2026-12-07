# Toolbox

Three read-only PowerShell scripts for questions the Intune admin center answers badly or not at all. They are a bonus to the course: no lab depends on them. Use them in your lab tenant during the course and in your own tenant afterwards.

| Script | Question it answers | Why not in the portal |
|---|---|---|
| [`Export-IntunePolicyDocumentation.ps1`](Export-IntunePolicyDocumentation.ps1) | What exactly is configured in my settings catalog policies, and to whom are they assigned? | The portal shows settings on screen only, one policy at a time. There is no export. |
| [`Compare-IntuneEntraDevices.ps1`](Compare-IntuneEntraDevices.ps1) | Which devices exist only in Intune or only in Entra ID, which are stale, disabled or report a different compliance state? | Intune and Entra ID show two separate device lists. Nothing joins them. |
| [`Get-IntunePolicyAssignmentsByGroup.ps1`](Get-IntunePolicyAssignmentsByGroup.ps1) | What does this group, device or user get from Intune – policies, apps, scripts, enrollment profiles, including nested groups and excludes? | The portal shows assignments per object, not per group. |

Every Graph request in these scripts is GET. Nothing is changed in the tenant.

## Builders

Web pages that write a rule or a script for you. They sign in nowhere and send nothing – everything stays in your browser. Status **draft**: not yet used in class.

| Page | Purpose | Lab |
|---|---|---|
| [Dynamic group rule builder](https://happelm.github.io/MDDMI/Toolbox/Builders/dynamic-group-builder.html) | Click together the membership rule for a dynamic device group, including what the Entra rule builder can't do (Autopilot IDs with `-any`, `-not`, brackets, more than five expressions). Optional PowerShell script that creates the group. | 1.4, 3.4 |
| [Shortcut builder](https://happelm.github.io/MDDMI/Toolbox/Builders/shortcut-builder.html) | Desktop and Start menu shortcuts (web links, Edge app windows, programs, network shares) with embedded icons, as a remediation that puts them back or as a Win32 app with install, uninstall and detection scripts. | 3.1, 3.2 |
| [Autopilot device name builder](https://happelm.github.io/MDDMI/Toolbox/Builders/autopilot-device-name-builder.html) | Own device names per serial number (template with counter or serial, or names from a list), checked against the Windows rules, written to the Autopilot device records by a Graph script with dry run. | 3.4 |

## Planners

Web pages that show your update settings on a timeline. Same as the builders: no sign-in, nothing leaves your browser. Status **draft**.

| Page | Purpose | Lab |
|---|---|---|
| [Update ring planner](https://happelm.github.io/MDDMI/Toolbox/Builders/update-ring-planner.html) | For devices with users: plan update rings and see on a timeline when each ring gets the monthly update and when the restart is forced. Zoom, scenarios, download as PNG or SVG. | 3.3 |
| [Maintenance window planner](https://happelm.github.io/MDDMI/Toolbox/Builders/maintenance-window-planner.html) | For kiosks, shop floor and other userless or critical devices: update rings combined with maintenance windows: see when each ring installs and restarts – inside the window or forced outside it by the deadline – with a zoom on the restart day and ready-made scenarios. Download as PNG or SVG. | 3.3 |

## Run a script

1. Download the script (open it on GitHub, **Download raw file**) to a folder, for example `C:\Toolbox`.
2. Open Windows PowerShell (not elevated) in that folder. The scripts install the module `Microsoft.Graph.Authentication` for your account if it is missing.
3. Run the script and sign in with an admin account of your tenant. The first run asks for consent to the read permissions.

```powershell
PowerShell.exe -ExecutionPolicy Bypass -File .\Export-IntunePolicyDocumentation.ps1
```

```powershell
PowerShell.exe -ExecutionPolicy Bypass -File .\Compare-IntuneEntraDevices.ps1 -StaleDays 90
```

```powershell
PowerShell.exe -ExecutionPolicy Bypass -File .\Get-IntunePolicyAssignmentsByGroup.ps1 -GroupName 'All Windows 11 Devices' -IncludeAllUsersAllDevices -ExportCsv -OutputFolder 'C:\Temp'
```

Every script has help with all parameters: `Get-Help .\<script>.ps1 -Full`.

| Script | Output | Graph permissions (delegated) |
|---|---|---|
| `Export-IntunePolicyDocumentation.ps1` | `C:\Temp\IntuneDocumentation\IntunePolicyDocumentation.html` and `.csv` | `DeviceManagementConfiguration.Read.All`, `Group.Read.All` |
| `Compare-IntuneEntraDevices.ps1` | Summary in the console, `C:\Temp\IntuneEntraDeviceComparison.csv` | `DeviceManagementManagedDevices.Read.All`, `Device.Read.All` |
| `Get-IntunePolicyAssignmentsByGroup.ps1` | Table in the console, CSV in `C:\Temp` with `-ExportCsv -OutputFolder 'C:\Temp'` | `DeviceManagementConfiguration.Read.All`, `DeviceManagementApps.Read.All`, `DeviceManagementScripts.Read.All`, `DeviceManagementServiceConfig.Read.All`, `DeviceManagementRBAC.Read.All`, `GroupMember.Read.All` |

CSV files use the delimiter `;` and UTF-8, so Excel with German regional settings opens them directly.

## Written with AI – checked by a human

These scripts were written with an AI assistant and then checked: every Graph URL against the Microsoft Graph reference and against a real tenant, read scopes only, paging over `@odata.nextLink`. Do the same before you trust a script that an AI writes for you:

- [ ] Only `GET` requests – search the script for `POST`, `PATCH`, `PUT`, `DELETE`, `Remove-`, `Set-`, `New-`.
- [ ] Only `Read` scopes in `Connect-MgGraph`, none ending in `ReadWrite`.
- [ ] Every Graph URL exists: `Find-MgGraphCommand -Uri '<url>' -Method GET` or the Graph reference on Microsoft Learn – `v1.0` or `beta`, property names in `$select` and `$filter`.
- [ ] Paging: the script follows `@odata.nextLink` (or uses `-All`). Without it, it silently stops after the first page.
- [ ] Result checked against the portal for at least one device, policy or group.

**Note:** The scripts run with your permissions. Your Intune role and scope tags decide what Graph returns.
