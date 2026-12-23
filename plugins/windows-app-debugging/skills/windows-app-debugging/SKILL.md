---
name: windows-app-debugging
description: 'Diagnose Windows app crashes, hangs, GPU/Electron issues via Event Viewer, process metrics, power/disk checks. Triggers on: app crashes on windows, application error 1000, app keeps closing, gpu crash, electron app crash, dwm crash, explorer crash, high cpu app, app freezing, blue screen check, event viewer crash, 0xc0000409, 0xc000027b, laptop overheating app.'
compatibility: Requiere un equipo con Windows y acceso a su terminal
---

> **Requisitos:** un equipo con Windows y acceso a su terminal. Si falta algo en este entorno, dilo, haz la parte que no lo necesita y explica cómo completarla. No simules resultados.

# Windows App Debugging

Fast triage in this order. Report root cause + fix.

## 1. Crash history (Event Viewer)

```powershell
Get-WinEvent -FilterHashtable @{LogName='Application'; Id=1000; StartTime=(Get-Date).AddDays(-7)} |
  ForEach-Object { if ($_.Message -match 'Nombre de aplicaci[oó]n con errores: ([^,]+)') { $matches[1] } } |
  Group-Object | Sort-Object Count -Descending
```
Also check `System` log Id 41/1001/6008 for BSOD/unexpected shutdown.

## 2. Live process metrics

```powershell
Get-Process | Sort-Object CPU -Desc | Select -First 10 Name,Id,CPU,@{n='RAM_MB';e={[int]($_.WS/1MB)}},@{n='Threads';e={$_.Threads.Count}}
```
- Threads > 1000 = thread leak (Electron/Chromium). Fix: update app; if persistent, reinstall.
- RAM growing monotonically = memory leak.

## 3. Disk space (Electron/WebView2 crash when C: > 90% full)

```powershell
(Get-PSDrive C).Free / 1GB
```
If < 10 GB free: clean Temp (>1d), npm cache (`npm cache clean --force`),
Windows Update cache, Recycle Bin.

## 4. GPU crashes (dwm.exe / app exits under load)

- Update GPU drivers (NVIDIA/AMD).
- In the crashing app: disable hardware acceleration / GPU compositing.
- Check `dxdiag` and Event Viewer Display driver Id 4101 (driver reset).

## 5. Power/thermal

- `powercfg /getactivescheme` — Performance plan + dusty laptop = throttle.
- Check temps (HWiNFORO/coretemp) > 95C = thermal shutdown.

## Report

One line per finding: `[app] [symptom] [root cause] [fix]`.
Never claim a fix without verifying the metric moved.
