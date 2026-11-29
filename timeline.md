
# Timeline – Lab 06: FTP Service Version Detection

## Investigation Timeline

| Sequence | Activity | Result |
|---|---|---|
| 1 | Started Metasploitable 2 in VMware | Target VM running |
| 2 | Executed `ifconfig` on Metasploitable | Confirmed target IP `192.168.174.129` |
| 3 | Executed `ping -c 4 192.168.174.129` from Ubuntu WSL | Four responses received; 0% packet loss |
| 4 | Launched `msfconsole` | Metasploit console started |
| 5 | Checked database using `db_status` | PostgreSQL selected, no active connection |
| 6 | Selected `auxiliary/scanner/ftp/ftp_version` | FTP Version Scanner loaded |
| 7 | Reviewed module information using `info` | Banner detection purpose examined |
| 8 | Reviewed module settings using `show options` | Available configuration examined |
| 9 | Configured `RHOSTS` | Target set to `192.168.174.129` |
| 10 | Configured `RPORT` | FTP port set to 21 |
| 11 | Configured `THREADS` | Thread count set to 1 |
| 12 | Reviewed final options | Target and port configuration verified |
| 13 | Executed `run` | FTP version scan completed |
| 14 | Examined scanner output | FTP banner returned |
| 15 | Recorded the banner | `vsFTPd 2.3.4` documented |
| 16 | Reviewed investigation limitations | No authentication or exploitation established |

## Key Observations

- The target was reachable from Ubuntu WSL.
- Metasploit started despite Ruby gem warnings.
- PostgreSQL was selected, but no active connection was reported.
- The FTP version detection module loaded successfully.
- The scanner was configured for TCP port 21.
- The FTP service returned the banner `vsFTPd 2.3.4`.
- The scanner completed against one target.
- No FTP authentication or file-transfer activities were performed.

## Final Status

**Lab status:** Completed

**Assessment type:** FTP service version detection

**Module:** auxiliary/scanner/ftp/ftp_version

**Target:** 192.168.174.129

**Target port:** TCP 21

**FTP banner:** vsFTPd 2.3.4

**Authentication performed:** No

**File transfer performed:** No

**Exploitation performed:** No

**Post-exploitation performed:** No

**Conclusion:** The FTP service successfully disclosed the banner `vsFTPd 2.3.4`. The result confirms service banner identification but does not establish a specific vulnerability or successful exploitation.
