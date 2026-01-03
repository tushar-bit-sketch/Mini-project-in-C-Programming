# Mini-project-in-C-Programming
Network Scanner - Penetration testing (network)
# Network Security Scanner & Packet Analyzer

A C-based network security simulation tool that demonstrates basic concepts of port scanning, vulnerability assessment, and packet traffic analysis for educational penetration testing.

---

## Description

This project simulates a Network Security Scanner and Packet Analyzer that helps beginners in cybersecurity understand how network reconnaissance and traffic analysis work, without actually scanning real networks.  
It includes a port scanner, a vulnerability assessment engine, and a packet capture simulator, all implemented in C using simple data structures and terminal output.

---

## Features

- Port Scanner  
  - Simulates scanning ports in a configurable range (currently 1–100).  
  - Shows open ports and maps them to common services (FTP, SSH, HTTP, HTTPS, DNS, etc.).  
  - Uses randomized logic to decide if ports are open or closed for realism.

- Vulnerability Assessment  
  - Rates the security posture based on the number of open ports:
    - Secure  
    - Moderate Risk  
    - High Risk  
    - Critical Risk  
  - Provides suggested remediation steps like closing unnecessary ports, enabling firewalls, and patching services.

- Network Packet Sniffer (Simulation)  
  - Randomly generates sample packets with:
    - Source and destination IPs  
    - Source and destination ports  
    - Protocol (TCP, UDP, HTTP, HTTPS)  
    - Packet size  
  - Prints a formatted list of captured packets.  
  - Provides a traffic summary with counts and percentages of:
    - HTTP packets  
    - HTTPS packets  
    - DNS queries  
    - SSH connections  

- Full Security Audit  
  - Combines:
    - Port scan on a target IP.  
    - Vulnerability assessment.  
    - Packet capture and traffic analysis.

---

## Code Structure

All logic is contained in a single C file (for example `scanner.c`) and is organized using structs and helper functions.

### Data Structures

- `PortInfo`  
  Represents information about a port (number, service name, status, response time).

- `ScanResult`  
  Stores the result of a port scan:
  - Target IP  
  - Number of open ports  
  - Number of closed ports  
  - Simulated scan duration

- `NetworkPacket`  
  Represents a simulated network packet:
  - Source IP, destination IP  
  - Source port, destination port  
  - Protocol  
  - Packet size  
  - Timestamp (field defined for extension)

### Core Functions

- `getServiceName(int port)`  
  Returns a service name string for a given port using a predefined list of common ports.

- `simulatePortStatus(int port)`  
  Simulates whether a port is open or closed, with some ports (for example 22, 80, 443) more likely to appear open.

- `scanIP(char *ip, int start_port, int end_port)`  
  Simulates scanning a range of ports on a given IP and returns a `ScanResult`.  
  Prints detected open ports and their services.

- `assessVulnerabilities(ScanResult result)`  
  Analyzes the scan result and prints:
  - Risk level (Secure / Moderate / High / Critical).  
  - Basic remediation steps.

- `capturePackets(int num_packets)`  
  Simulates capturing `num_packets` network packets and prints:
  - Per-packet details (IPs, ports, protocol, size).  
  - Summary statistics of HTTP, HTTPS, DNS, and SSH traffic.

- `displayMenu()`  
  Prints the main menu with the available operations.

- `main()`  
  Entry point:
  - Displays menu.  
  - Accepts user choice:
    - 1 → Port scan only.  
    - 2 → Packet capture and analysis only.  
    - 3 → Full security audit (scan + capture).  
  - Handles invalid options.

---

## Getting Started
## Code
```
//Network Scanner - Penetration testing (network)

#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <time.h>
#include <ctype.h>
#define MAX_PORTS 65536
#define MAX_HOSTS 256
#define MAX_LOG 500
typedef struct 
{
    int port;
    char service[20];
    int status;  // for instance 1=open, 0=closed
    int response_time;
} PortInfo;
typedef struct 
{
    char ip[20];
    int open_ports;
    int closed_ports;
    int scan_time;
} ScanResult;
typedef struct 
{
    char src_ip[20];
    char dest_ip[20];
    int src_port;
    int dest_port;
    char protocol[10];
    int packet_size;
    char timestamp[30];
} NetworkPacket;
// these are some common port definitions
const struct 
{
    int port;
    char service[15];
} COMMON_PORTS[] = 
{
    {21, "FTP"},
    {22, "SSH"},
    {25, "SMTP"},
    {53, "DNS"},
    {80, "HTTP"},
    {110, "POP3"},
    {143, "IMAP"},
    {443, "HTTPS"},
    {465, "SMTPS"},
    {587, "SMTP"},
    {993, "IMAPS"},
    {995, "POP3S"},
    {3306, "MySQL"},
    {3389, "RDP"},
    {5432, "PostgreSQL"},
    {5900, "VNC"},
    {8080, "HTTP-ALT"},
    {8443, "HTTPS-ALT"},
    {27017, "MongoDB"},
    {6379, "Redis"}
};
int NUM_COMMON = 20;
// get service name by using port
char* getServiceName(int port) 
{
    for (int i = 0; i < NUM_COMMON; i++) 
    {
        if (COMMON_PORTS[i].port == port) 
        {
            return (char*)COMMON_PORTS[i].service;
        }
    }
    return "UNKNOWN";
}
// this is to simulate port scanning (randomly determine if open/closed)
int simulatePortStatus(int port) 
{
    int chance = rand() % 100;
    if (port == 22 || port == 80 || port == 443) return 1;  // this means that the port is always open
    if (port == 3306 || port == 5432) return (chance > 70);   // this means that the port is sometimes open
    return 0;  // this means that the port is mostly closed
}
// this scans a single IP address
ScanResult scanIP(char *ip, int start_port, int end_port) 
{
    ScanResult result;
    strcpy(result.ip, ip);
    result.open_ports = 0;
    result.closed_ports = 0;
    result.scan_time = (rand() % 50) + 10;
    printf("\n- Scanning %s (Ports %d-%d)...\n", ip, start_port, end_port);
    printf("- Estimated time: %d seconds\n\n", result.scan_time);
    for (int port = start_port; port <= end_port; port++) 
    {
        int status = simulatePortStatus(port);
        if (status) 
        {
            result.open_ports++;
            printf("  ✓ Port %5d: OPEN    (%s)\n", port, getServiceName(port));
        } 
        else 
        {
            result.closed_ports++;
        }
    }
    return result;
}
// this is for the vulnerability assessment based on open ports
void assessVulnerabilities(ScanResult result) 
{
    printf("\n╔═══════════════════════════════════════════════════════════════════╗\n");
    printf("║                        VULNERABILITY ASSESSMENT                               ║\n");
    printf("╚═══════════════════════════════════════════════════════════════════╝\n\n");
    printf("Target IP: %s\n", result.ip);
    printf("Open Ports Found: %d\n", result.open_ports);
    printf("Closed Ports: %d\n", result.closed_ports);
    printf("Scan Duration: %d seconds\n\n", result.scan_time);
    printf("[RISK ASSESSMENT]\n");
    if (result.open_ports == 0) 
    {
        printf("🟢 STATUS: SECURE\n");
        printf("✓ No exposed services found\n");
    } 
    else if (result.open_ports <= 2) 
    {
        printf("🟡 STATUS: MODERATE RISK\n");
        printf("⚠ Few services exposed (likely necessary)\n");
        printf("⚠ Verify firewall rules\n");
    } 
    else if (result.open_ports <= 5) 
    {
        printf("🟠 STATUS: HIGH RISK\n");
        printf("⚠ Multiple services exposed\n");
        printf("⚠ Run vulnerability scan on identified services\n");
        printf("⚠ Implement network segmentation\n");
    } 
    else 
    {
        printf("🔴 STATUS: CRITICAL RISK\n");
        printf("⚠ MANY services exposed!\n");
        printf("⚠ Immediate action required\n");
        printf("⚠ Consider host lockdown\n");
    }
    printf("\n[REMEDIATION STEPS]\n");
    printf("1. Identify critical services\n");
    printf("2. Close unnecessary ports\n");
    printf("3. Enable firewall rules\n");
    printf("4. Update services (patch management)\n");
    printf("5. Monitor for suspicious activity\n");
}
// to simulate packet capture
void capturePackets(int num_packets) 
{
    printf("\n╔═══════════════════════════════════════════════════════════════════╗\n");
    printf("║                  NETWORK PACKET SNIFFER - TRAFFIC ANALYSIS                    ║\n");
    printf("╚═══════════════════════════════════════════════════════════════════╝\n\n");
    const char *ips[] = {"192.168.1.100", "10.0.0.50", "172.16.0.10"};
    const char *protocols[] = {"TCP", "UDP", "HTTP", "HTTPS"};
    printf("- Starting packet capture...\n");
    printf("- Capturing %d packets\n\n", num_packets);
    printf("%-15s %-15s %-8s %-8s %-8s %-12s\n", "Source IP", "Dest IP", "S.Port", "D.Port", "Proto", "Size(bytes)");
    printf("════════════════════════════════════════════════════════════════════\n");
    int http_count = 0, https_count = 0, dns_count = 0, ssh_count = 0;
    for (int i = 0; i < num_packets; i++) 
    {
        int src_idx = rand() % 3;
        int proto_idx = rand() % 4;
        int src_port = 1024 + (rand() % 65000);
        int dest_port = rand() % 1024;
        int size = 64 + (rand() % 1472);
        printf("%-15s %-15s %-8d %-8d %-8s %-12d\n",
               ips[src_idx],
               ips[(src_idx + 1) % 3],
               src_port,
               dest_port,
               protocols[proto_idx],
               size);
        if (strcmp(protocols[proto_idx], "HTTP") == 0) http_count++;
        else if (strcmp(protocols[proto_idx], "HTTPS") == 0) https_count++;
        else if (dest_port == 53) dns_count++;
        else if (src_port == 22 || dest_port == 22) ssh_count++;
    }
    printf("\n[TRAFFIC SUMMARY]\n");
    printf("HTTP Packets: %d (%.1f%%)\n", http_count, (float)http_count/num_packets*100);
    printf("HTTPS Packets: %d (%.1f%%)\n", https_count, (float)https_count/num_packets*100);
    printf("DNS Queries: %d (%.1f%%)\n", dns_count, (float)dns_count/num_packets*100);
    printf("SSH Connections: %d (%.1f%%)\n", ssh_count, (float)ssh_count/num_packets*100);
}
//this is the main menu for choosing the action to be performed
void displayMenu() 
{
    printf("\n╔═══════════════════════════════════════════════════════════════════╗\n");
    printf("║                NETWORK SECURITY SCANNER & PACKET ANALYZER                     ║\n");
    printf("║                 Port Scanner | Vulnerability Assessment                       ║\n");
    printf("╚═══════════════════════════════════════════════════════════════════╝\n\n");
    printf("1. Scan IP for Open Ports\n");
    printf("2. Capture & Analyze Network Packets\n");
    printf("3. Full Security Audit (Scan + Capture)\n");
    printf("\nSelect option (1-3): ");
}
int main() 
{
    srand(time(NULL));
    int choice;
    char ip[20];
    displayMenu();
    scanf("%d", &choice);
    getchar();
    switch(choice) 
    {
        case 1:
            printf("\nEnter IP address to scan: ");
            fgets(ip, 20, stdin);
            ip[strcspn(ip, "\n")] = 0;
            printf("\n╔═══════════════════════════════════════════════════════════════════╗\n");
            printf("║                       PORT SCANNING IN PROGRESS...                            ║\n");
            printf("╚═══════════════════════════════════════════════════════════════════╝\n");
            ScanResult result = scanIP(ip, 1, 100);
            assessVulnerabilities(result);
            break;
        case 2:
            capturePackets(20);
            break;
        case 3:
            printf("\nEnter IP address to scan: ");
            fgets(ip, 20, stdin);
            ip[strcspn(ip, "\n")] = 0;
            printf("\n╔═══════════════════════════════════════════════════════════════════╗\n");
            printf("║                     FULL SECURITY AUDIT INITIATED...                          ║\n");
            printf("╚═══════════════════════════════════════════════════════════════════╝\n");
            ScanResult audit_result = scanIP(ip, 1, 100);
            assessVulnerabilities(audit_result);
            capturePackets(15);
            break;
        default:
            printf("Invalid option!\n");
    }
    printf("\n[SCAN COMPLETE]\n\n");
    return 0;
}
//end of code--
```

### Prerequisites

- C compiler (for example `gcc`).  
- Works on:
  - Linux  
  - macOS  
  - Windows (with MinGW or similar).

### Compilation

```bash
gcc scanner.c -o scanner
