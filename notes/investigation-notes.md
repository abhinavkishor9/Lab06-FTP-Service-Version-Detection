
# Investigation Notes – Lab 06: FTP Service Version Detection

## 1. Investigation Summary

This investigation examined the FTP service exposed by a Metasploitable 2 virtual machine using the Metasploit Framework.

During Lab 02, TCP port 21 was identified as open on the target. This lab focused on identifying the FTP service software and version information through banner detection.

The Metasploit auxiliary module `auxiliary/scanner/ftp/ftp_version` was selected, configured, and executed against the target.

The scanner successfully returned the FTP banner:

`vsFTPd 2.3.4`

The investigation was restricted to service identification. No authentication or file-transfer operations were performed.

## 2. Target Information

| Attribute | Observed Value |
|---|---|
| Target system | Metasploitable 2 |
| Target IP | 192.168.174.129 |
| Network interface | eth0 |
| IPv4 address | 192.168.174.129 |
| Subnet mask | 255.255.255.0 |
| Broadcast address | 192.168.174.255 |
| Attacker environment | Ubuntu WSL |

The target IP address was verified from the Metasploitable console using:

`ifconfig`

The `eth0` interface was UP and reported the IPv4 address `192.168.174.129`.

## 3. Network Connectivity Validation

From Ubuntu WSL, the following command was executed:

`ping -c 4 192.168.174.129`

### Result

| Metric | Result |
|---|---|
| Packets transmitted | 4 |
| Packets received | 4 |
| Packet loss | 0% |
| Minimum RTT | 1.125 ms |
| Average RTT | 1.338 ms |
| Maximum RTT | 1.464 ms |

### Observation

All four ICMP echo requests received responses from the target.

This confirmed network-level reachability between Ubuntu WSL and Metasploitable 2 at the time of testing.

## 4. Metasploit Environment Validation

Metasploit was launched using:

`msfconsole`

The console reported:

- Metasploit version: `6.5.12-dev-`
- Existing database reported as running during startup.
- Ruby gem warnings involving `base64` and `logger`.

The database status was checked using:

`db_status`

### Result

`postgresql selected, no connection`

### Observation

Metasploit started successfully, but an active PostgreSQL connection was not established in this session.

Despite this, the FTP version scanner loaded and executed successfully.

The database connection status did not prevent collection of the FTP banner during this exercise.

## 5. Module Selection

The following module was selected:

`use auxiliary/scanner/ftp/ftp_version`

Module information was reviewed using:

`info`

### Module Details

| Attribute | Value |
|---|---|
| Module name | FTP Version Scanner |
| Module path | auxiliary/scanner/ftp/ftp_version |
| Module category | Auxiliary scanner |
| Purpose | Identify FTP service version by reading its banner |
| Module rank | Normal |
| Reference | RFC 959 |

The module description states that it attempts to identify the version of an FTP service by reading its banner.

## 6. Module Configuration

The available options were reviewed using:

`show options`

The following configuration was applied:

| Option | Configured value | Purpose |
|---|---|---|
| RHOSTS | 192.168.174.129 | Target IP address |
| RPORT | 21 | FTP control port |
| THREADS | 1 | Scanning concurrency |

The target was configured using:

`set RHOSTS 192.168.174.129`

The FTP port was configured using:

`set RPORT 21`

The thread count was configured using:

`set THREADS 1`

The configuration was verified again using:

`show options`

### Final Configuration

| Option | Final value |
|---|---|
| RHOSTS | 192.168.174.129 |
| RPORT | 21 |
| THREADS | 1 |

All displayed values matched the intended target configuration.

## 7. Scanner Execution

The module was executed using:

`run`

### Actual Output

```text
[+] 192.168.174.129:21 - FTP Banner: vsFTPd 2.3.4
[*] 192.168.174.129:21 - Scanned 1 of 1 hosts (100% complete)
[*] Auxiliary module execution completed
```

## 8. Findings

### Finding 1 – FTP Service Response

**Status:** Confirmed

The scanner successfully received an FTP banner from:

`192.168.174.129:21`

This confirms that the FTP service returned a response to the version detection module.

### Finding 2 – FTP Banner Identification

**Status:** Confirmed

The returned banner was:

`vsFTPd 2.3.4`

This confirms that the FTP service disclosed the product and version string `vsFTPd 2.3.4`.

The result is a banner-based identification and does not independently verify the installed binary.

### Finding 3 – Scanner Execution

**Status:** Confirmed

The scanner reported:

`Scanned 1 of 1 hosts (100% complete)`

The module completed its execution and successfully returned the FTP banner.

### Finding 4 – Database Connection Status

**Status:** Confirmed

The `db_status` command returned:

`postgresql selected, no connection`

The FTP scanner nevertheless completed successfully.

Database connectivity was therefore unavailable during this session, but it did not prevent the banner-identification activity.

## 9. Evidence-Based Assessment

| Observation | Interpretation |
|---|---|
| Target returned four ping responses | Target was reachable |
| Metasploit started successfully | Framework was operational |
| Database status showed no connection | Active PostgreSQL connection was unavailable |
| FTP scanner loaded | Module selection was successful |
| Target port 21 returned a banner | FTP service responded |
| Banner was `vsFTPd 2.3.4` | Software/version string disclosed by the service |
| One of one hosts scanned | Scanner execution completed |

### Potential Security Considerations

- The disclosed FTP software/version string may warrant further vulnerability research.
- Traditional FTP does not provide encryption for its control and data connections.
- FTP authentication and access configuration may require separate security assessment.
- Service banners can disclose information useful during reconnaissance.

### What Was Not Established

The investigation did not establish:

- That the installed FTP binary is authentic or unmodified.
- That a specific vulnerability is present.
- That the service is exploitable.
- Whether anonymous FTP authentication is permitted.
- Whether valid credentials are available.
- Whether remote directories are accessible.
- Whether files can be uploaded, downloaded, or modified.
- Whether a successful compromise is possible.

## 10. Investigation Conclusion

The Metasploit FTP version detection module successfully connected to the Metasploitable 2 target on TCP port 21.

The service returned the banner:

`vsFTPd 2.3.4`

This confirms that the FTP service disclosed this software/version string during the scan.

The Metasploit database connection was unavailable during the session, but the banner scan still completed successfully.

The investigation remained limited to service identification. No authentication, file transfer, or exploitation was performed.

The returned banner provides a basis for further security research, but it does not independently establish a vulnerability or exploitability.

## 11. Lessons Learned

- Verify target connectivity before service enumeration.
- Review module information and configuration before execution.
- Understand the difference between an FTP control connection and data connection.
- Recognize the importance of service banners during reconnaissance.
- Distinguish a disclosed version string from verified software installation.
- Record database connection problems separately from scanner execution.
- Do not assume that a completed scan proves a service is secure or vulnerable.
