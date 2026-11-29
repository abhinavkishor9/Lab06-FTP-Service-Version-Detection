
# Troubleshooting Notes – Lab 06: FTP Service Version Detection

## 1. Overview

This document records the environment checks, startup warnings, database connection observation, module configuration, and scanner execution encountered during FTP service version detection against Metasploitable 2.

The lab was performed using Ubuntu WSL, VMware Workstation, Metasploitable 2, and Metasploit Framework.

## 2. Target Network Verification

### Observation

The Metasploitable 2 network configuration was checked using:

`ifconfig`

The `eth0` interface reported:

- IPv4 address: `192.168.174.129`
- Broadcast address: `192.168.174.255`
- Subnet mask: `255.255.255.0`
- Interface state: UP

### Validation

From Ubuntu WSL:

`ping -c 4 192.168.174.129`

### Result

- Four packets transmitted.
- Four packets received.
- Zero percent packet loss.
- Average response time: 1.338 ms.

### Conclusion

Network connectivity was working. No network troubleshooting or VMware adapter changes were required during this exercise.

## 3. Metasploit Startup Warnings

### Observation

When `msfconsole` was launched, Ruby displayed warnings involving unresolved or ambiguous gem specifications.

The affected gems were:

- `base64`
- `logger`

Multiple installed versions were listed.

### Result

Despite the warnings:

- Metasploit started successfully.
- The console displayed version `6.5.12-dev-`.
- The FTP version detection module loaded.
- The scanner executed successfully.
- The FTP banner was returned.

### Conclusion

The Ruby warnings were non-blocking during this exercise.

No gem cleanup, package modification, or Ruby environment changes were required.

**Troubleshooting lesson:** Do not modify installed gems merely because a warning appears. First determine whether it causes an actual operational problem.

## 4. PostgreSQL Database Connection

### Observation

During Metasploit startup, the console displayed:

`Running the 'init' command for the database: Existing database running`

However, when the following command was executed:

`db_status`

The result was:

`postgresql selected, no connection`

### Interpretation

The startup message and the `db_status` result represent different observations.

Although the startup process reported an existing database as running, Metasploit did not have an active PostgreSQL connection during the session.

### Result

The FTP scanner still executed successfully and returned the service banner.

### Conclusion

Database connectivity was unavailable during this exercise, but it did not prevent the FTP version detection module from operating.

No database repair or reinitialization was performed.

**Troubleshooting lesson:** Check `db_status` rather than assuming that a startup message confirms an active database connection.

## 5. FTP Version Detection Module

### Observation

The following module was selected:

`auxiliary/scanner/ftp/ftp_version`

The module information was reviewed using:

`info`

The description indicated that it identifies FTP service versions by reading the server banner.

### Result

The module loaded successfully.

The options were displayed using:

`show options`

### Conclusion

No module loading or configuration error occurred.

## 6. Module Configuration

### Observation

The initial options showed:

- RHOSTS was empty.
- RPORT was set to 21.
- THREADS was set to 1.

### Actions

The target was configured:

`set RHOSTS 192.168.174.129`

The FTP port was explicitly configured:

`set RPORT 21`

The thread count was configured:

`set THREADS 1`

### Validation

The options were reviewed again using:

`show options`

### Result

| Option | Final value |
|---|---|
| RHOSTS | 192.168.174.129 |
| RPORT | 21 |
| THREADS | 1 |

### Conclusion

The scanner was correctly configured for the intended target and FTP service.

## 7. FTP Scanner Execution

### Observation

The module was executed using:

`run`

### Result

The scanner returned:

`FTP Banner: vsFTPd 2.3.4`

It also reported:

`Scanned 1 of 1 hosts (100% complete)`

### Conclusion

The FTP service responded successfully, and the scanner retrieved its banner.

No connection refusal, timeout, or banner retrieval error was observed.

## 8. Issues That Did Not Occur

The following problems were not encountered:

- Target connectivity failure.
- Metasploit console startup failure.
- FTP module loading failure.
- Missing target configuration.
- FTP connection failure.
- Banner retrieval failure.
- Scanner execution failure.

The database connection was unavailable, but it did not block the FTP scan.

## 9. Final Status

| Component | Status |
|---|---|
| Metasploitable VM | Running |
| Target IP verification | Successful |
| WSL-to-target connectivity | Successful |
| Metasploit startup | Successful |
| PostgreSQL connection | Unavailable |
| FTP module selection | Successful |
| Target configuration | Successful |
| FTP service response | Successful |
| Banner identification | Successful |
| Scanner execution | Completed |

## 10. Key Takeaway

The FTP version detection exercise completed successfully despite a non-blocking database connection issue and Ruby startup warnings.

The service returned the banner `vsFTPd 2.3.4` through TCP port 21.

This exercise demonstrates the importance of separating framework startup, database connectivity, module execution, and successful service identification when troubleshooting a security assessment.
