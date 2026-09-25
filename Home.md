Welcome to the MacSentinel wiki!
# 📚 MacSentinel Wiki & Technical Documentation

Welcome to the **MacSentinel** technical documentation. This guide explains the core concepts behind macOS background monitoring, state transitions, and security analysis.

---

## 🔍 Understanding macOS Power States

macOS uses advanced power management to perform tasks while conserving battery:

### 1. Dark Wake (Low-Power State)
* **What it is:** A state where the Mac's CPU wakes up to perform background tasks (e.g., Power Nap, Find My, iCloud Sync, Time Machine backups) while the display and keyboard lights remain **OFF**.
* **Security Relevance:** While meist legitimate, unexpected or high-frequency Dark Wakes during midnight hours can indicate persistent background agents, unauthorized network calls, or TCC permission abuse.

### 2. Full Wake
* **What it is:** The display powers ON, and the system is fully active (either triggered by user input, clamshell opening, or external display connection).

### 3. BLE (Bluetooth Low Energy) Address Rotation
* **What it is:** macOS regularly rotates its Bluetooth MAC address to prevent third-party physical tracking.
* **Privacy Relevance:** Tracking these rotations verifies that macOS privacy mechanisms are functioning correctly.

---

## 🛠️ How MacSentinel Works

MacSentinel queries the native macOS `log` subsystem using targeted predicates to extract background telemetry without installing heavy background daemons or kernel extensions:

1. **Log Extraction:** Executes system log queries filtered for specific subsystems (`com.apple.sharing`, `com.apple.authkit`, `com.apple.SkyLight`, `sharingd`, `akd`).
2. **Event Classification:** Categorizes events into `DARK_WAKE`, `FULL_WAKE`, `PRIVACY`, `AUTH`, and `SECURITY`.
3. **Anomaly Heuristics:** Flags events occurring between **1:00 AM and 6:00 AM** as potential anomalies for further investigation.

---

## 📊 Sample Output & Threat Hunting Scenario

When running `python3 mac_sentinel.py`, the output displays:

```text
=================================================================
        MACSENTINEL - BACKGROUND WAKE & ACTIVITY REPORT
=================================================================
 TOTAL SUMMARY:
  • Background Wakes (Dark Wake)  : 12 times
  • Full User Wakes               : 2 times
  • MAC Address Refreshes (BLE)   : 4 times
  • iCloud / Auth Checks          : 8 times
  • [ANOMALY] Suspicious Night    : 1 events detected!

 EVENT TIMELINE (CHRONOLOGICAL):
-----------------------------------------------------------------
[2026-09-25 03:14:22] [DARK_WAKE  ] [ANOMALY] Device woke up in background.
[2026-09-25 08:30:10] [FULL_WAKE  ] [NORMAL] Display turned on.
=================================================================