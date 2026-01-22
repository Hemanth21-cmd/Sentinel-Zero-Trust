# Sentinel Zero Trust Gateway

## Project Overview
Sentinel Zero Trust is a network security infrastructure project that implements a "Never Trust, Always Verify" architecture. It acts as a mandatory checkpoint for all network traffic, using a Python engine to audit and log connection attempts in a virtualized Linux environment.

## Core Features
* **Zero Trust Architecture:** Every data packet is intercepted and logged before being routed.
* **Traffic Inspection Engine:** Custom Python script built to capture real-time network metadata.
* **Automated Security Auditing:** Generates persistent logs for forensic analysis and monitoring.

## Technical Implementation
* **OS:** Kali Linux Purple (VirtualBox)
* **Logic:** Python 3 (Socket & Traffic Handling)
* **Networking:** IP Forwarding, Network Gateway Configuration, Routing Tables


