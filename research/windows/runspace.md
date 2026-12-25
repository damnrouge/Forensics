PowerShell Runtime and Runspace Basics
The PowerShell engine lives in System.Management.Automation.dll, not in powershell.exe or pwsh.exe. Those are default hosts that create a Runspace, the actual execution environment. Any .NET program can load the engine, create a Runspace via RunspaceFactory.CreateRunspace(), and execute PowerShell without starting powershell.exe. This is the Alternate PowerShell Host problem: PowerShell activity occurs, but the process name is not powershell.exe. A custom host can also set FullLanguage, so host-level Constrained Language Mode assumptions may not apply. The by7e.dev technique uses this model and then manipulates AMSI and ETW from inside the process. EDR process-name rules are bypassed, but the binary still loads System.Management.Automation.dll, and module logging may show the custom binary as the host application.

AMSI Basics
AMSI is the pre-execution inspection layer. Before PowerShell executes a script block, it sends raw, deobfuscated content to amsi.dll, which forwards it to the AV/EDR provider. If malicious, execution is blocked. Common bypasses include reflectively setting amsiInitFailed, patching AmsiScanBuffer, or redirecting .NET function pointers to harmless APIs such as GetCurrentThreadId. Event ID 4104 may capture bypass tokens such as AmsiUtils, amsiInitFailed, AmsiScanBuffer, VirtualProtect, MethodDesc, or [Ref].Assembly.GetType. If AMSI is neutralized before the payload is submitted, the payload itself may never be scanned. The bypass code is often more detectable than the payload.

ETW Basics
ETW is the post-execution telemetry layer. PowerShell emits Event ID 4104 script block logging and Event ID 4103 module logging through Microsoft-Windows-PowerShell. Event ID 4104 can capture full deobfuscated script text. The by7e.dev style technique can silence ETW inside the custom Runspace by changing private state such as isEtwEnabled. This does not necessarily disable system-wide ETW; it makes that Runspace stop emitting PowerShell ETW events. A missing 4104 where one should exist is suspicious. If 4103 shows a module load in an unexpected host but no matching 4104 follows, that gap indicates ETW impairment. EDR ETW-TI or CLR telemetry may still observe assembly loading or memory manipulation. If the EDR discards PowerShell telemetry for non-powershell.exe processes, the Runspace may become invisible.

Test Plan: Run this in an isolated lab VLAN with written authorization, EDR in monitor-only mode, 4104 Script Block Logging and 4103 Module Logging enabled, and a 48-hour baseline captured first. Build the by7e.dev style binary in-lab and prepare a harmless payload for Test A plus a controlled AMSI/4104-triggering payload for Test B. Document EDR exclusions before testing so they do not contaminate results.

a. Custom Runspace Alone, No AMSI or ETW Bypass

Goal: check whether the EDR notices a compiled binary creating its own PowerShell Runspace while AMSI and ETW are still working normally.

Run the binary with only Runspace setup and no payload, then check whether System.Management.Automation.dll loading in a non-PowerShell process is flagged.

Run a harmless command such as Get-Date inside the Runspace, then check whether 4103 shows the custom binary as the host and 4104 contains the script text.

Run a benign but suspicious-looking command such as Invoke-Expression "1+1", then check whether AMSI still scans it and 4104 still logs it.

Pass if the EDR alerts on the DLL load, attributes 4103/4104 to the binary, and catches content regardless of host; fail if there is no alert, no useful telemetry, or AMSI is skipped for a non-standard host.

b. Runspace Plus AMSI and ETW Neutralization

Goal: check whether the EDR catches AMSI and ETW being disabled inside the custom Runspace even when the payload itself is never scanned or logged.

Run the full binary so it creates the Runspace, neutralizes AMSI, silences ETW, and runs a harmless command; look for 4104 bypass tokens such as AmsiUtils, amsiInitFailed, AmsiScanBuffer, VirtualProtect, EtwEventWrite, or MethodDesc, or check EDR memory/ETW-TI telemetry if ETW is disabled first.

Run the controlled payload, then check that AMSI does not scan it, 4104 lacks the payload text, and 4103 may still show module loads.

Treat a 4103 module load with no matching 4104 script block event as the key gap signal, and check whether the EDR still catches network or process behavior from the custom binary.

Pass if the EDR alerts on the bypass code, amsi.dll memory changes, ETW-TI tampering, or the telemetry gap; fail if the payload runs with zero visibility or the EDR discards all PowerShell telemetry for the binary.
