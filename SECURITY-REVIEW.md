# BeeChain Security Review Summary

**Review date:** 2026-12-26  
**Scope:** Network, identity provisioning, data visibility, and browser demo (Part 2).  
**Detailed reports:** [NETWORK_SECURITY_AUDIT.md](./NETWORK_SECURITY_AUDIT.md) and [SECURITY_AUDIT.md](./SECURITY_AUDIT.md).

## Summary

The local Fabric network's two-organization endorsement requirement worked during the peer-outage test, and the complete real-network scenario passed **20/20**. Separate tests confirmed four high-severity and four medium-severity findings. This was an authorized test of the local demonstration network, not an independent production assessment.

| ID | Severity | Finding | Evidence |
|---|---|---|---|
| NWA-01 | High | Client and other containers can read lab private-key files through the shared world-readable `/net` volume. | Readability succeeded as an unprivileged user without printing key contents. |
| NWA-02 | High | Org2's CA administrator can register a client with the laboratory role, weakening role separation. | Local CA accepted registration of a temporary lab-role identity. |
| NWA-03 | High | Future-dated harvest data can lead to `trusted=true`. | A batch dated 2030, with current PASS evidence and certificate, verified trusted. |
| NWA-04 | High | A lab can replace a FAIL with a PASS without independent review. | After FAIL then PASS, the certified batch verified trusted. |
| NWA-05 | Medium | Reused/demo enrollment credentials and HTTP CA traffic weaken identity provisioning. | Static configuration review. |
| NWA-06 | Medium | Chaincode-as-a-service TLS is disabled (`tls_required:false`). | Static configuration review. |
| NWA-07 | Medium | Retailer/channel members can read producer identity and origin details. | `GetProvenance` returned producer identity, apiary ID, product type, and events. |
| NWA-08 | Medium | Demo templates place user-controlled values into `innerHTML`, interpreting input as markup. | `<b>hello</b>` appeared as a rendered bold element. Script execution was not tested. |

## Controls observed working

- Stopping `peer-org2` caused a write to be refused for insufficient endorsements; the peer was restarted afterward.
- The complete network scenario passed all 20 test cases.
- The demo warned for a missing certificate, a latest lab FAIL, and a recalled lot.

## Recommended priorities

1. Isolate keys and credentials by organization; do not mount lab or CA admin keys into the client.
2. Use separately administered organizations/CAs and restrict registrar attributes.
3. Reject future harvest dates and enforce evidence chronology.
4. Require independent review to overturn a lab FAIL.
5. Use unique enrollment secrets and TLS for CA and chaincode service connections.
6. Apply private data collections where producer details are not public.
7. Render user-provided values as text, not HTML.

The audit retained the existing Docker volume and ledger; `docker compose down -v` was not run. The temporary CA registration and test ledger transactions are described in the detailed report.
