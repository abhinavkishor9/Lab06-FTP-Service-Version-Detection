# Lab06-FTP-Service-Version-Detection
## Overview
### 1. Introduction to FTP

FTP stands for File Transfer Protocol.

It is a network protocol designed to transfer files between computers over a network.

An FTP server allows clients to connect and perform operations such as:

- Uploading files.
- Downloading files.
- Listing remote directories.
- Managing remote files, depending on permissions.

FTP is commonly used for transferring files between networked systems.

### 2. FTP Communication

FTP uses separate connections for control and data transfer.

#### Control Connection

The control connection is used to exchange commands and server responses.

It normally uses TCP port 21.

#### Data Connection

The data connection is used for transferring files and directory listings.

Its behavior depends on the FTP operating mode.

- Active FTP traditionally uses TCP port 20 for the server-side data connection.
- Passive FTP uses a separately negotiated server port for data transfer.

For this investigation, the focus is on the FTP control connection.

### 3. What Is an FTP Banner?

An FTP banner is a greeting message returned by an FTP server when a client establishes a control connection.

A typical FTP greeting begins with response code `220`, indicating that the service is ready.

The banner may disclose:

- Server software name.
- Product version.
- Operating-system information.
- Additional server identification details.

This information can help identify the software exposed by the service.

### 4. What Is FTP Version Detection?

FTP version detection is the process of identifying the software and version information disclosed by an FTP server.

A security analyst uses this information to understand what service is running on a target system.

The collected information may support:

- Service inventory.
- Software identification.
- Version research.
- Vulnerability assessment.
- Security configuration review.

However, a banner is information returned by the service. It does not independently prove which binary is installed or whether a vulnerability is present.

### 5. Metasploit FTP Version Scanner

Metasploit provides an auxiliary scanner for FTP banner identification:

`auxiliary/scanner/ftp/ftp_version`

The module attempts to identify an FTP service version by reading its banner.

The scanner primarily collects information from the FTP control connection.

It does not need to perform FTP authentication or file transfers to identify the banner.

### 6. Important Module Options

| Option | Purpose |
|---|---|
| RHOSTS | Specifies the target IP address or addresses |
| RPORT | Specifies the FTP service port |
| THREADS | Controls the number of concurrent scanning threads |

The default FTP port is normally TCP 21.

The actual configuration should always be checked using:

`show options`

### 7. Understanding FTP Service Responses

FTP servers communicate using numerical response codes.

Common examples include:

| Response code | Meaning |
|---|---|
| 220 | Service ready |
| 221 | Service closing control connection |
| 230 | User logged in |
| 331 | Username accepted; password required |
| 530 | Not logged in |

For banner identification, the initial server greeting is the primary information of interest.

This lab does not attempt to authenticate to the FTP service.

### 8. Security Considerations

Traditional FTP does not encrypt its control and data connections.

This means information exchanged over an unprotected FTP connection may be exposed to network observation.

Secure alternatives include FTP over TLS, commonly referred to as FTPS.

Service version disclosure can also provide useful reconnaissance information.

An older or unexpected server version may warrant additional review, but version information alone does not establish a vulnerability.

### 9. Application to This Lab

During Lab 02, the Metasploit TCP port scanner reported TCP port 21 as open on the Metasploitable 2 target.

Lab 06 used the following module:

`auxiliary/scanner/ftp/ftp_version`

The target was:

`192.168.174.129`

The scanner successfully returned:

`vsFTPd 2.3.4`

This confirmed that the FTP service disclosed the product and version string through its banner.

The investigation remained limited to service identification. Authentication, file transfer, and exploitation were not performed.

### 10. Conclusion

FTP service version detection helps security analysts identify information disclosed by an FTP service.

Metasploit's FTP version scanner provides a practical method for collecting banner information from a target.

The important analytical principle is to distinguish between a service-reported banner, independently verified software installation, and a confirmed vulnerability.

All conclusions should be based on the information actually returned by the target.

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

## Lab Objectives

### Primary Objective

To identify the FTP software and version information disclosed by a remote FTP service using Metasploit's auxiliary scanning capabilities.

### Technical Objectives

1. Understand the role of FTP in network file transfer.
2. Identify the purpose of the FTP control connection.
3. Understand the significance of TCP port 21.
4. Explain the difference between FTP control and data connections.
5. Understand the purpose of FTP service banners.
6. Navigate the Metasploit FTP version detection module.
7. Examine scanner options and configure the target correctly.
8. Execute the FTP banner detection scan.
9. Identify the software and version string returned by the target.
10. Record service information for further security assessment.

### Analytical Objectives

- Distinguish a server-reported banner from verified software installation.
- Understand the limitations of banner-based identification.
- Recognize why software version information is useful during reconnaissance.
- Avoid treating version disclosure as automatic proof of vulnerability.
- Separate service identification from authentication and file-transfer testing.
- Document framework and database issues independently from scanner results.
- Record findings using direct evidence from the scanner output.

### Investigation Outcome

Successfully perform FTP service version detection against the designated Metasploitable 2 target.

Collect and analyze the FTP banner returned by the service, identify the software information disclosed, and document any limitations in the assessment.

The exercise must remain restricted to service identification. Authentication attacks, file transfer, exploitation, and post-exploitation are outside its scope.


## Lab Scenario

### Background

During an earlier network reconnaissance exercise, a Metasploitable 2 virtual machine was identified as exposing TCP port 21.

This port is commonly used by the FTP control connection. However, identifying an open port does not reveal which FTP software is running or what version information is disclosed by the service.

Further service enumeration is required to identify the exposed FTP implementation.

### Investigation Scenario

As part of a controlled security assessment, a security analyst is tasked with identifying the FTP service running on the Metasploitable 2 target.

The analyst uses Ubuntu WSL to communicate with the target virtual machine hosted in VMware.

After verifying network connectivity and launching Metasploit, the analyst selects the FTP Version Scanner auxiliary module.

The scanner is configured for the target IP address and TCP port 21. It then attempts to retrieve the FTP greeting and identify any software information disclosed by the server.

### Investigation Tasks

The analyst will:

- Verify the target's current IP address.
- Confirm connectivity from Ubuntu WSL.
- Review the FTP version detection module.
- Configure the target address and FTP port.
- Execute the banner detection scan.
- Record the exact banner returned by the server.
- Identify the software and version string disclosed.
- Evaluate what the banner establishes and what remains unknown.

### Assessment Boundaries

The exercise is restricted to FTP service identification through banner detection.

No FTP login attempts, anonymous authentication testing, password guessing, directory browsing, file uploading, downloading, modification, or exploitation will be performed.

The analyst must distinguish between information disclosed by the FTP banner and independently verified software or vulnerability information.

### Expected Outcome

The analyst is expected to produce an evidence-based investigation record identifying the FTP banner returned by the target and explaining its relevance to service reconnaissance.

The final assessment should clearly state what information was confirmed, what potential security concerns may require further review, and what was not established by the banner scan.

This exercise provides practical experience in service fingerprinting and the interpretation of network service identification information.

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

