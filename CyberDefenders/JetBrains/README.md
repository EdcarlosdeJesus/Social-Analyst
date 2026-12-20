# JetBrains Investigation

## Overview

This investigation analyzes network traffic captured in a PCAP file to identify suspicious activity targeting a JetBrains TeamCity server.

The investigation focuses on identifying unusual HTTP requests, unauthorized account creation, malicious plugin upload, webshell activity, and command execution.

## Lab Objective

The objective of this investigation is to analyze the network traffic and identify the attack sequence, from initial reconnaissance to command execution on the compromised server.

## Investigation Timeline

### 1. Server Discovery

The attacker first interacted with the TeamCity REST API to identify information about the target server.

The response disclosed the following environment information:

- **Product:** JetBrains TeamCity
- **Version:** 2023.11.3
- **Build:** 147512
- **Operating System:** Linux
- **Architecture:** amd64
- **Java Version:** 17.0.7

### 2. Unauthorized Account Creation

The attacker then used the TeamCity API to create a new user account with administrative privileges.

The account was assigned the `SYSTEM_ADMIN` role, providing elevated access to the TeamCity environment.

### 3. Authentication Token Creation

After creating the administrative account, the attacker generated an authentication token.

This token was subsequently used to authenticate further requests to the TeamCity server.

### 4. System Information Discovery

The attacker queried the JVM system properties endpoint to gather additional information about the server environment.

The response exposed details including the operating system, Java environment, TeamCity installation paths, and the account running the service.

### 5. Malicious Plugin Upload

The attacker uploaded a ZIP archive through the TeamCity plugin upload functionality.

The uploaded archive contained a malicious JSP component capable of executing operating system commands.

### 6. Webshell Command Execution

After the malicious plugin was enabled, the attacker accessed the JSP component and supplied commands through the `cmd` parameter.

Commands such as `ls`, `whoami`, and `pwd` were executed on the compromised server, confirming remote command execution.

## Environment

- **Platform:** CyberDefenders
- **Lab:** JetBrains
- **Analysis Type:** Network / PCAP Analysis
- **Primary Tool:** Wireshark
