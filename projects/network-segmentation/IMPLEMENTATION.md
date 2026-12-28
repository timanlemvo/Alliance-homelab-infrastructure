# Implementation: Network Segmentation and Edge

## 1. Edge

1. Built a small container in the DMZ for the tunnel connector, with a pinned image.
2. Allowed one path: DMZ to the reverse proxy over HTTPS. Dropped everything else toward internal networks.
3. Ran the old and new connectors side by side until the new one had soaked.
4. Stopped the old connector, confirmed the public endpoint still answered, and then removed it.

The connector's token comes from Infisical at deploy time and is not kept on disk.

Testing from inside the DMZ found that the Services network was still reachable, because the default posture allowed it. The block was added and the test repeated.

## 2. Forensics segment

The two DFIR VMs moved to their own segment. Both were then tested against a list: DNS, internet, and the evidence store open. Documentation, hypervisors, home automation, and the gateway's management page blocked.

## 3. Policy cleanup

1. Took a configuration backup.
2. Removed policies for zones with no networks, rules that could not match, and rules shadowed by an earlier copy.
3. Kept everything with live hits, and every isolation rule.
4. Ran smoke tests.

The table went from 250 entries to 148 in that pass.

## 4. Public domain

- One proxied hostname, served through the tunnel
- DNSSEC active
- SPF, DMARC, DKIM, and MX records that say the domain sends and receives no mail

## 5. How rules are tested

- Test from the source host, with the actual protocol. One segment rejects ping by design, so a failed ping proves nothing.
- Test a blocked path as well as an allowed one.
- Refer to rules by name. Their index changes when another rule moves.
- Remember that traffic to the gateway itself is matched by a different rule set from traffic through it.

## 6. Issues hit and fixed

| Issue | Cause | Fix |
|-------|-------|-----|
| Drop rule blocked all internet access | Destination left as Any | Set it to the internal network list |
| Public endpoint returned empty 401s | The setup wizard attached an access policy | Rebuilt the route |
| Rule on port 443 refused | A console feature reserves the port | Used address and port rules instead |
| Monitoring inside K3s flapped | Cluster DNS mixed internal and public answers | Pinned the domain to a public resolver there |
