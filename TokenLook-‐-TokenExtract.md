# Introduction

## Extraction from Outlook app memory (`No Exfiltration`)

* The method of extracting JWT tokens from outlook app memory has already been highlighted before [https://mrd0x.com/stealing-tokens-from-office-applications/](https://mrd0x.com/stealing-tokens-from-office-applications/) 
* For our purpose, we created a simple `C#` program that uses legitimate Process Dump binary from Microsoft in combination with custom parsing to extract tokens from the Outlook process memory 
* Process Dump binary can be downloaded from [https://learn.microsoft.com/en-us/sysinternals/downloads/procdump](https://learn.microsoft.com/en-us/sysinternals/downloads/procdump)

### `extract_noexfil.cs`
* This version of the program is a simple extractor, that works in following steps:
   * The program first looks for `ProcessDump.exe` in the current directory
   * Once the Process Dump binary is found, the program looks for PID of the running Outlook APP
   * During testing it was found that Outlook APP on windows can run as either `OUTLOOK.exe` or `otlk.exe`
   * Hence the program falls back to `otlk.exe` if `OUTLOOK.exe` is not found
   * Once the process ID is found, the program executes ProcessDump against the outlook process ID to create a full memory dump
   * The memory is saved to the current user's APPDATA directory.
   * The memory dump is then parsed chunk by chunk, to extract human readable strings and saved to a TXT file locally.
   * JWT tokens can be extracted from the TXT file by searching for a pattern `eyJ0`

### Verifying Extracted tokens 
* From the extracted JWT tokens, we are looking for a JWT token which on [decoding](https://jwt.ms/) has the "aud" value set to `https://outlook.office.com` or `https://outlook.office365.com` 

### JWT token structure

### Example run
<p align="center">
  <img src="https://raw.githubusercontent.com/vrikodar/TokenLook/refs/heads/main/Images/program_exe_noexfil.png" alt="Image Description">
</p>

## RubberDucky for Outlook memory dump exfiltration (`Physical access to device`)