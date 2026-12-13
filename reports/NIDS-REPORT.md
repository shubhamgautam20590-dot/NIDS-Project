# Network Intrusion Detection System (NIDS) Using Suricata

## 1. Project Overview

This project demonstrates the implementation of a Network Intrusion Detection System (NIDS) using Suricata on Ubuntu Linux.

The objective is to monitor network traffic, identify suspicious activities, and generate alerts using custom detection rules.

## 2. Tools and Technologies

- Operating System: Ubuntu Linux
- IDS Engine: Suricata
- Network Analysis: Nmap
- Traffic Testing: Ping
- Configuration: YAML
- Detection Rules: Suricata Rule Language
- Virtualization: Oracle VirtualBox

## 3. Network Configuration

- Network Interface: enp0s3
- HOME_NET: 10.0.2.0/24
- Monitoring Mode: Network Intrusion Detection
- Rule File: local.rules

## 4. Custom Detection Rules

### Rule 1: ICMP Traffic Detection

Detects ICMP traffic originating from the configured HOME_NET.

SID: 1000001

Alert message: LOCAL ICMP Traffic Detected

### Rule 2: Possible TCP Port Scan Detection

Detects repeated TCP SYN packets from the same source within a configured time window.

SID: 1000002

Threshold: 15 packets within 10 seconds.

Alert message: Possible TCP Port Scan Detected

## 5. Testing and Results

### Test 1: ICMP Traffic Detection

Command used:

`ping -c 5 10.0.2.2`

Result: Suricata generated alerts for matching ICMP traffic.

### Test 2: TCP Port Scan Detection

Command used:

`sudo nmap -sS -p 1-100 10.0.2.2`

Result: Suricata generated an alert for suspected TCP SYN scanning activity.

## 6. Evidence

The project includes screenshots documenting:

- Suricata installation.
- Network and rule configuration.
- Custom detection rules.
- ICMP detection testing.
- TCP port scan detection testing.
- Final project folder structure.

Alert logs are stored in the logs and evidence directories.

## 7. Limitations

- The project uses a controlled VirtualBox network environment.
- Detection depends on the configured rules and thresholds.
- The TCP SYN rule is a basic detection mechanism and may produce false positives or miss other scanning techniques.
- Suricata is operating as an IDS in this project; it detects and alerts but does not automatically block traffic.
- This implementation is a learning project, not a production-hardened security deployment.

## 8. Conclusion

The project successfully demonstrates the installation and configuration of Suricata, creation of custom detection rules, monitoring of network traffic, and generation of alerts for ICMP traffic and possible TCP port scanning.

It provides practical experience with network monitoring, intrusion detection, and basic network security analysis.

