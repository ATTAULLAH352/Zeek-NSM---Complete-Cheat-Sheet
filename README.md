```markdown
# 🔹 Zeek Network Security Monitor - Complete Cheat Sheet

A comprehensive guide to Zeek (formerly Bro) - an open-source network security monitoring tool for analyzing network traffic and detecting security threats.

---

## 📋 Table of Contents
- [Basic Commands](#basic-commands)
- [Navigating Logs](#navigating-logs)
- [Signatures (IDS Rules)](#signatures-ids-rules)
- [Zeek Scripts](#zeek-scripts)
- [Frameworks](#frameworks)
- [Package Management](#package-management-zkg)
- [Advanced Analysis](#advanced-analysis)

---

## 🚀 Basic Commands

### Version & System Control
```bash
zeek -v                     # Display Zeek version
sudo su                     # Elevate privileges
zeekctl                     # Start ZeekControl module
zeekctl status              # Check Zeek status
zeekctl start               # Start Zeek
zeekctl stop                # Stop Zeek
```

### Processing PCAP Files
```bash
# Open PCAP file
zeek -C -r sample.pcap      # -C ignore checksum errors, -r read pcap

# Note: Logs are generated in the same folder as the PCAP file
```

**Key Flags:**
- `-C` - Ignore checksum errors
- `-r` - Read from PCAP file
- `-s` - Load signature file

---

## 📊 Navigating Logs

### Basic Log Operations
```bash
ls                          # List directory content
cat conn.log                # Display content of a file
zeek-cut                    # Cut specific columns (fields) from logs
```

### Parsing Connection Logs
```bash
# Extract specific fields in readable format
cat conn.log | zeek-cut uid proto id.orig_h id.orig_p id.resp_h id.resp_p
```

**Common Log Files:**
- `conn.log` - Connection data
- `http.log` - HTTP requests
- `dns.log` - DNS queries
- `files.log` - File transfers
- `notice.log` - Detected anomalies
- `signatures.log` - Signature matches
- `intel.log` - Intelligence framework hits

---

## 🔍 Signatures (IDS Rules)

### Common Signature Filters

```
src-ip, dst-ip              # Source/destination IP addresses
src-port, dst-port          # Source/destination ports
ip-proto                    # TCP, UDP, ICMP, ICMP6, IP, IP6
payload                     # Packet payload
http-request                # HTTP request components
http-request-header
http-request-body
http-reply-header
http-reply-body
ftp                         # FTP traffic
same-ip                     # Source and destination same IP
event                       # Event name
```

### HTTP Password Detection

```zeek
signature http-password { 
  ip-proto == tcp 
  dst-port == 80 
  payload /.*password.*/ 
  event "Cleartext Password Found!" 
}
```

### FTP Username Detection

```zeek
signature ftp-username {
  ip-proto == tcp
  ftp /.*USER.*/
  event "FTP Username Input Found!"
}
```

### FTP Brute Force Detection

```zeek
signature ftp-brute {
  ip-proto == tcp
  payload /.*530.*Login.*incorrect.*/
  event "FTP Brute-force Attempt!"
}
```

### Running Signatures

```bash
# Run Zeek with signature file
zeek -C -r sample.pcap -s sample.sig
zeek -C -r http.pcap -s http-password.sig

# Read signature results
cat notice.log | zeek-cut id.orig_h id.resp_h msg
cat signatures.log | zeek-cut src_addr dest_addr sig_id event_msg
cat signatures.log | zeek-cut sub_msg
cat notice.log | zeek-cut sub
```

### FTP Admin Detection Example

```bash
zeek -C -r ftp.pcap -s ftp-admin.sig
cat signatures.log | zeek-cut src_addr dst_addr event_msg sub_msg | sort -r | uniq
```

---

## 📝 Zeek Scripts

### Script Locations

```bash
# Base scripts (core functionality)
/opt/zeek/share/zeek/base

# User scripts (custom scripts)
/opt/zeek/share/zeek/site

# Policy scripts (pre-built detection)
/opt/zeek/share/zeek/policy

# Main configuration
/opt/zeek/share/zeek/site/local.zeek
```

### Loading Scripts

```zeek
load @/script/path          # Load by path
load @script-name           # Load by name
```

### DHCP Hostname Extraction

**Using tcpdump:**
```bash
sudo tcpdump -ntr smallFlows.pcap port 67 or port 68 -e -vv | \
  grep 'Hostname Option' | awk -F: '{print $2}' | sort -nr | uniq | nl
```

**Using tshark:**
```bash
tshark -V -r smallFlows.pcap -Y "udp.port==67 or udp.port==68" \
  -T fields -e dhcp.option.hostname | nl | awk NF
```

**Using Zeek:**
```bash
zeek -C -r smallFlows.pcap dhcp-hostname.zeek
```

### DHCP Script Example

```zeek
event dhcp_message (c: connection, is_orig: bool, msg: DHCP::Msg, options: DHCP::Options) { 
  print options$host_name; 
}
```

### Init/Done Event Handlers

```zeek
event zeek_init() { 
  print("Started Zeek!"); 
}

event zeek_done() { 
  print("Stopped Zeek!"); 
}
```

### Running Scripts

```bash
# Run custom script on PCAP
zeek -C -r sample.pcap 101.zeek
```

### New Connection Detection

```zeek
event new_connection(c: connection) { 
  print("###########################################################"); 
  print(fmt("Source Host: %s # %s ->", c$id$orig_h, c$id$orig_p)); 
  print(fmt("Destination Host: %s # %s <-", c$id$resp_h, c$id$resp_p)); 
}
```

### Signature Match Event Handler

```zeek
event signature_match (state: signature_state, msg: string, data: string) { 
  if (state$sig_id == "ftp-admin") { 
    print("Signature hit! → #FTP-Admin "); 
  } 
}
```

```bash
zeek -C -r ftp.pcap -s ftp-admin.sig 201.zeek
```

### Running All Local Scripts

```bash
# Load all scripts in local.zeek
zeek -C -r ftp.pcap local

# Detect FTP brute-forcing with policy script
zeek -C -r ftp.pcap /opt/zeek/share/zeek/policy/protocols/ftp/detect-bruteforcing.zeek
```

---

## 🔧 Frameworks

### Loading Frameworks

```zeek
load @$PATH/base/frameworks/framework-name
```

### File Hashing Framework

**Script Example:**
```zeek
@load /opt/zeek/share/zeek/policy/frameworks/files/hash-all-files.zeek
```

**Usage:**
```bash
zeek -C -r case1.pcap hash-demo.zeek
cat files.log | zeek-cut md5 sha1 sha256
```

**Purpose:** Automatically generates MD5, SHA1, and SHA256 hashes for all files transferred over the network.

### File Extraction Framework

```bash
# Extract all files from PCAP
zeek -C -r case1.pcap /opt/zeek/share/zeek/policy/frameworks/files/extract-all-files.zeek

# List extracted files
ls extract_files | nl

# Identify file types
file * | nl

# Analyze file metadata
cat files.log | zeek-cut fuid conn_uids tx_hosts rx_hosts mime_type extracted | nl

# Search for specific file UID
grep -rin CZruIO2cqspVhLuAO9 * | column -t | nl | less -S
```

**Purpose:** Extracts files from network traffic for further analysis (malware detection, forensics).

### Intelligence Framework

**Script Example:**
```zeek
@load policy/frameworks/intel/seen
@load policy/frameworks/intel/do_notice
redef Intel::read_files += { "/opt/zeek/intel/zeek_intel.txt" };
```

**Usage:**
```bash
zeek -C -r case1.pcap intelligence-demo.zeek
cat intel.log | zeek-cut uid id.orig_h id.resp_h seen.indicator matched
```

**Purpose:** Matches network traffic against threat intelligence feeds (IPs, domains, hashes).

---

## 📦 Package Management (zkg)

### Basic Commands

```bash
zkg install package_path      # Install package from local path
zkg install git_url           # Install package from Git repository
zkg list                      # List installed packages
zkg remove                    # Remove installed package
zkg refresh                   # Check for package updates
zkg upgrade                   # Update installed packages
```

### Sniffpass Package Example

**Installation:**
```bash
zkg install zeek/cybera/zeek-sniffpass
```

**Usage:**
```bash
zeek -Cr http.pcap sniff-demo.zeek
```

**Script Content:**
```zeek
@load /opt/zeek/share/zeek/site/zeek-sniffpass
```

**Alternative Usage:**
```bash
zeek -Cr http.pcap /opt/zeek/share/zeek/site/zeek-sniffpass
zeek -Cr http.pcap zeek-sniffpass
```

**Analyze Results:**
```bash
cat notice.log | zeek-cut id.orig_h id.resp_h proto note msg
```

**Purpose:** Detects cleartext passwords in HTTP, FTP, IMAP, POP3, and SMTP traffic.

---

## 🌍 Advanced Analysis

### GeoIP Location Analysis

**Usage:**
```bash
zeek -Cr case1.pcap geoip-conn
```

**Extract Geographic Data:**
```bash
cat conn.log | zeek-cut uid id.orig_h id.resp_h \
  geo.orig.country_code geo.orig.region geo.orig.city \
  geo.orig.latitude geo.orig.longitude \
  geo.resp.country_code geo.resp.region geo.resp.city
```

**Purpose:** Maps IP addresses to geographic locations for threat hunting and incident response.

---

## 💡 Key Concepts

### Event-Driven Architecture
Zeek uses an event-driven model where network traffic triggers events that scripts can handle. This allows for real-time analysis and custom detection logic.

### Signature vs. Script Detection
- **Signatures**: Pattern-based detection (similar to Snort rules)
- **Scripts**: Behavioral analysis with complex logic and state tracking

### Log Files vs. Real-Time Monitoring
- **Offline Analysis**: Process PCAP files with `-r` flag
- **Live Monitoring**: Use `zeekctl` to monitor network interfaces

### Framework Modularity
Zeek's framework system allows you to:
- Hash files automatically
- Extract files for forensics
- Integrate threat intelligence
- Track protocol anomalies

---

## 📚 Common Use Cases

1. **Malware Detection**: Hash extraction + file extraction + intelligence matching
2. **Credential Harvesting**: HTTP/FTP password detection with sniffpass
3. **Brute Force Detection**: FTP/SSH login attempt monitoring
4. **Threat Hunting**: GeoIP analysis + intelligence framework
5. **Forensic Analysis**: File extraction + DHCP hostname tracking
6. **Protocol Anomalies**: Custom scripts for detecting non-standard behavior

---

## 🎯 Best Practices

- Always use `-C` flag when processing PCAPs with potential checksum errors
- Combine multiple frameworks for comprehensive analysis
- Use `zeek-cut` for efficient log parsing
- Keep intelligence feeds updated for accurate detection
- Create custom scripts for organization-specific threats
- Test signatures on known-good traffic before deployment

---

## 📖 Additional Resources

- **Official Documentation**: https://docs.zeek.org
- **Package Hub**: https://packages.zeek.org
- **Community Scripts**: https://github.com/zeek
- **Training**: https://zeek.org/training

---

## 📌 Quick Reference Card

| Task | Command |
|------|---------|
| Process PCAP | `zeek -C -r file.pcap` |
| Load signature | `zeek -C -r file.pcap -s sig.sig` |
| Run script | `zeek -C -r file.pcap script.zeek` |
| Parse logs | `cat conn.log \| zeek-cut field1 field2` |
| Extract files | `zeek -C -r file.pcap extract-all-files.zeek` |
| Hash files | `zeek -C -r file.pcap hash-all-files.zeek` |
| Install package | `zkg install package-name` |

---

**Note**: This cheat sheet assumes Zeek is installed at `/opt/zeek/`. Adjust paths based on your installation directory.

**Version**: Updated for Zeek 5.x+

**License**: MIT

**Contributors**: Network Security Community
```
