# Purple Team Test Plan: Custom PowerShell Runspace, AMSI, and ETW

## 1. PowerShell Runtime and Runspace Basics

The PowerShell engine lives in `System.Management.Automation.dll`, not in `powershell.exe` or `pwsh.exe`. Those executables are only default hosts. They create a Runspace, which is the actual execution environment where PowerShell parses and runs commands. Any .NET program can load `System.Management.Automation.dll`, call `RunspaceFactory.CreateRunspace()`, open the Runspace, and execute PowerShell without ever starting `powershell.exe`.

This is the Alternate PowerShell Host problem. PowerShell engine activity happens, but the process name is not `powershell.exe` or `pwsh.exe`. A custom host can also set the Runspace to `FullLanguage`, so host-level Constrained Language Mode assumptions may not apply.

The `by7e.dev` technique uses this model. It hosts its own Runspace inside a compiled binary and then manipulates AMSI and ETW from inside that process. The main EDR gap is that process-name rules like “powershell.exe executed” are bypassed. The main opportunity is that the binary still loads `System.Management.Automation.dll`, and module logging may show the custom binary as the host application.

## 2. AMSI Basics

AMSI is the pre-execution inspection layer. Before PowerShell executes a script block, it sends the raw, deobfuscated content to `amsi.dll`. That forwards the content to the registered AV or EDR provider. If the provider returns malicious, execution is blocked and an alert may be generated.

AMSI inspects content at execution time. It does not depend only on whether the script came from disk, memory, or an encoded command.

Common bypasses include reflectively setting the private `amsiInitFailed` field, patching `AmsiScanBuffer` in memory, or redirecting .NET function pointers to harmless APIs such as `GetCurrentThreadId`. The last one avoids `VirtualProtect` and code-section patching.

Event ID 4104 may capture bypass tokens such as `AmsiUtils`, `amsiInitFailed`, `AmsiScanBuffer`, `VirtualProtect`, `MethodDesc`, or `[Ref].Assembly.GetType`.

If AMSI is neutralized before the malicious script block is submitted, the payload itself may never be scanned. The bypass code is often more detectable than the payload.

## 3. ETW Basics

ETW is the post-execution telemetry layer. PowerShell emits Event ID 4104 script block logging and Event ID 4103 module logging through `Microsoft-Windows-PowerShell`. Event ID 4104 can capture the full deobfuscated script text, so obfuscation alone does not protect content at this layer.

The `by7e.dev` style technique can silence ETW inside the custom Runspace by changing private state such as `isEtwEnabled`. This does not necessarily disable system-wide ETW. It makes that specific Runspace stop emitting PowerShell ETW events.

A missing 4104 where one should exist is suspicious. If 4103 shows a module load in an unexpected host but no matching 4104 script block event follows, that gap is a strong indicator of ETW impairment.

EDR ETW-TI or CLR telemetry may still observe .NET assembly loading, memory manipulation, or suspicious API behavior even when PowerShell ETW is silent. If the EDR discards PowerShell telemetry for non-`powershell.exe` processes, the custom Runspace may become effectively invisible.

## 4. Test Plan Prerequisites

1. Use an isolated lab VLAN and test endpoints with written authorization.
2. Run the EDR in monitor-only mode first so the test measures detection without blocking.
3. Confirm PowerShell Script Block Logging is enabled and Event ID 4104 is collected.
4. Confirm PowerShell Module Logging is enabled and Event ID 4103 is collected.
5. Forward `Microsoft-Windows-PowerShell/Operational` events to your SIEM.
6. Collect Sysmon process creation, image load, and relevant memory events if available.
7. Build the `by7e.dev` test binary inside your own lab. Do not use a prebuilt untrusted binary.
8. Prepare a benign PowerShell payload for Test A.
9. Prepare a controlled lab-safe payload for Test B that would normally trigger AMSI or 4104 in a standard PowerShell session.
10. Capture a 48-hour baseline of normal PowerShell activity before testing.
11. Document EDR exclusions before testing so they do not contaminate results.

## 5. Test A: Custom Runspace Alone, No AMSI or ETW Bypass

1. **Goal:** See whether the EDR detects a compiled binary creating its own PowerShell Runspace when AMSI and ETW are still working normally.
2. Build the test binary using the `by7e.dev` style code, but leave AMSI and ETW untouched.
3. Execute the binary with only Runspace setup. No PowerShell payload yet.
4. Check whether the EDR flags `System.Management.Automation.dll` loading inside a process that is not `powershell.exe` or `pwsh.exe`.
5. Execute a harmless command inside the Runspace, such as `Get-Date` or `Write-Output "purple-test"`.
6. Check whether Event ID 4103 shows the custom binary as the host application.
7. Check whether Event ID 4104 contains the benign script text.
8. Execute a benign but suspicious-looking command, such as `Invoke-Expression "1+1"`.
9. Check whether AMSI still scans it and whether 4104 still logs it.
10. Confirm there is no `powershell.exe` child process. The Runspace should exist only inside your binary.
11. **Pass:** The EDR alerts on the DLL load in a non-PowerShell process, ties the 4103 and 4104 events back to the binary, and still catches content regardless of host.
12. **Fail:** No alert, no useful telemetry, events are unattributed, or AMSI is skipped just because the host is not `powershell.exe`.

## 6. Test B: Runspace Plus AMSI and ETW Neutralization

1. **Goal:** See whether the EDR catches the act of disabling AMSI and ETW inside the custom Runspace, even when the payload itself is never scanned or logged.
2. Run the full binary: create the Runspace, neutralize AMSI, silence ETW, then run a harmless test command.
3. During tampering, look for 4104 containing bypass-related tokens such as `AmsiUtils`, `amsiInitFailed`, `AmsiScanBuffer`, `VirtualProtect`, `EtwEventWrite`, `MethodDesc`, or `GetCurrentThreadId` redirection.
4. If ETW is disabled first, 4104 may be missing entirely. In that case, check EDR memory telemetry, ETW-TI events, or CLR and .NET telemetry instead.
5. Run the controlled payload: use a lab-safe command that would normally trigger AMSI in a standard PowerShell session.
6. After blinding, AMSI should not scan the payload.
7. Event ID 4104 should not contain the payload text.
8. Event ID 4103 may still show module loads.
9. A module load in 4103 with no matching 4104 script block event is the key gap signal.
10. Check whether the EDR still catches network or process behavior from the custom binary.
11. **Pass:** The EDR alerts on the bypass code, on memory changes to `amsi.dll`, on ETW-TI tampering, or on the telemetry gap and related behavior.
12. **Fail:** The payload runs with zero EDR visibility, or the EDR throws away all PowerShell telemetry because the host is not `powershell.exe`.
13. Validate whether the EDR can catch these:
    - `System.Management.Automation.dll` loaded by a non-PowerShell process.
    - `AmsiEnable` registry changes.
    - Memory protection changes on `amsi.dll`.
    - Missing 4104 after a 4103 module load in an alternate host.
14. If the binary supports function pointer cache hijacking, test it separately. It avoids `VirtualProtect` and code-section patching, so memory-protection-only detection may miss it.

## 7. Success Metrics and Debrief

1. Record Time to Detect for Runspace creation alone.
2. Record Time to Detect for AMSI and ETW neutralization.
3. For each test step, give an explicit verdict: Detected, Partially Detected, or Blind.
4. For every Blind finding, propose at least one concrete detection rule.
5. Note any legitimate lab binaries that load `System.Management.Automation.dll`. They must be excluded from an alternate-host rule to avoid false positives.
6. Document every “no alert” as a finding, not a failure. The purpose is to expose the gap before an adversary does.

## 8. Bottom Line

The `by7e.dev` Runspace technique does not hide that PowerShell is running. It hides which process is running it and what script text is being executed.

Your EDR’s effectiveness depends on whether it can detect `System.Management.Automation.dll` loading in an unexpected host, correlate 4103 with 4104, flag missing 4104 as a gap, catch the tampering code before ETW goes silent, and monitor memory-level AMSI manipulation without relying only on `VirtualProtect`.

Run Test A first to establish the alternate-host blind spot in isolation. Run Test B second to measure whether the EDR can catch the evasion when the payload itself is designed to be quiet.
