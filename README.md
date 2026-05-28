# Nmap Network Scanning Project

## Overview
This project demonstrates network reconnaissance and OS detection using Nmap on Kali Linux. The scan was performed to identify live hosts, filtered ports, and possible operating systems on the target network.

## Tools Used
- Kali Linux
- Nmap
- Firefox Browser

## Scan Features
- Service Version Detection
- OS Detection
- Aggressive Scan
- XML Report Generation
- HTML Report Analysis

## Command Used

```bash
sudo nmap -sT -A -v -O -sV -oX scan.xml 192.168.0.1
