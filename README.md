# Firewall Setup and Rule Testing

## Objective
Configure and test firewall rules on Windows Firewall and Linux UFW to allow or block traffic.

## Steps
1. Open firewall tool:
   - Windows: `wf.msc`
   - Linux: `sudo ufw status`

2. List current rules:
   - Windows: Inbound/Outbound rules
   - Linux: `sudo ufw status verbose`

3. Block Telnet (port 23):
   - Windows: New inbound rule → TCP → Port 23 → Block
   - Linux: `sudo ufw deny 23/tcp`

4. Test the rule:
   - Run `telnet localhost 23` (should be blocked).

5. Allow SSH (port 22):
   - Windows: New inbound rule → TCP → Port 22 → Allow
   - Linux: `sudo ufw allow 22/tcp`

6. Remove test rule:
   - Windows: Delete **Block Telnet** rule
   - Linux: `sudo ufw delete deny 23/tcp`

## Summary
Firewalls filter traffic based on defined rules (ports, protocols, IPs).
- **Blocked** Telnet traffic (port 23).
- **Allowed** SSH traffic (port 22).
- Successfully managed firewall rules.

## Deliverables
- Firewall rule configuration screenshots (Windows GUI or UFW terminal output).
