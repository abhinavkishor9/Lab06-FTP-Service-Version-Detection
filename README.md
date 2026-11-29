
# Lab 06 – FTP Service Version Detection

## Overview

This lab focuses on identifying the FTP server software and version information exposed by a Metasploitable 2 virtual machine.

During Lab 02 – Network Reconnaissance and Service Enumeration, TCP port 21 was identified as open on the target. Lab 06 builds on that finding by examining the FTP service banner using Metasploit's auxiliary version detection module.

The module `auxiliary/scanner/ftp/ftp_version` was used to connect to the target and retrieve its FTP banner.

The scanner successfully identified the service banner as:

`vsFTPd 2.3.4`

The exercise was limited to service identification. No FTP authentication, file transfer, or exploitation was performed.

## Lab Environment

| Component | Details |
|---|---|
| Attacker environment | Ubuntu 24.04 under WSL |
| Target | Metasploitable 2 |
| Target IP | 192.168.174.129 |
| Target network interface | eth0 |
| Framework | Metasploit Framework |
| Metasploit version | 6.5.12-dev- |
| Database | PostgreSQL selected; no active connection reported |
| Auxiliary module | auxiliary/scanner/ftp/ftp_version |
| Target service | FTP |
| Target port | TCP 21 |

## Objectives

- Understand FTP and its control connection.
- Understand the purpose of FTP service banners.
- Identify the FTP server software and version information.
- Use Metasploit's FTP version detection module.
- Review scanner configuration and execution results.
- Interpret banner information without assuming vulnerability.
- Document service identification evidence accurately.

## Activities Performed

1. Started the Metasploitable 2 virtual machine in VMware.
2. Verified the target IP address using `ifconfig`.
3. Tested connectivity from Ubuntu WSL using `ping`.
4. Launched Metasploit Framework.
5. Checked database status using `db_status`.
6. Selected `auxiliary/scanner/ftp/ftp_version`.
7. Reviewed module information using `info`.
8. Examined module options using `show options`.
9. Configured the target IP using `RHOSTS`.
10. Configured the FTP port using `RPORT`.
11. Set the scanning thread count to 1.
12. Reviewed the final configuration.
13. Executed the FTP version scanner.
14. Recorded and analyzed the returned FTP banner.

## Module Configuration

| Option | Configured value |
|---|---|
| RHOSTS | 192.168.174.129 |
| RPORT | 21 |
| THREADS | 1 |

## Key Finding

The Metasploit FTP version scanner returned:

`FTP Banner: vsFTPd 2.3.4`

This confirms that the FTP service disclosed the banner `vsFTPd 2.3.4` through TCP port 21.

The scanner completed its execution against one target.

## Analysis

The returned banner identifies the FTP service as reporting `vsFTPd 2.3.4`.

This is useful service-identification information and can support further security assessment.

However, banner information alone does not independently verify the installed software binary, its integrity, or its vulnerability status.

The investigation did not test FTP authentication, anonymous access, directory permissions, file transfers, or exploitation.

## Database Observation

During this session, Metasploit startup reported that an existing database was running.

However, `db_status` returned:

`postgresql selected, no connection`

The FTP version scanner still executed successfully and returned the service banner.

The database connection issue was recorded separately and was not required to obtain the banner during this exercise.

## Scope and Limitations

This lab was restricted to FTP service version detection.

The following activities were not performed:

- FTP authentication.
- Anonymous login testing.
- Password guessing or brute-force attacks.
- Directory browsing.
- File uploading or downloading.
- File modification or deletion.
- Exploitation.
- Payload execution.
- Session creation.
- Post-exploitation.

The result represents the banner disclosed by the FTP service during the scan. It is not a complete security assessment of the FTP server.

## Conclusion

The Metasploit FTP version detection module successfully connected to the target's FTP service on TCP port 21 and retrieved the banner `vsFTPd 2.3.4`.

The exercise demonstrated how service banners can disclose software identification information during network reconnaissance.

The result provides a basis for further vulnerability research, but no vulnerability or successful exploitation was established.

## Tools Used

- Metasploit Framework
- Ubuntu 24.04 under WSL
- Metasploitable 2
- VMware Workstation
- PostgreSQL database
  
## Key Learning

FTP version detection helps identify software information disclosed by an FTP server. A returned banner is an important reconnaissance observation, but it must not automatically be treated as proof of the installed software version or a confirmed vulnerability.
