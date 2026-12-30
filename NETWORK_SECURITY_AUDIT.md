# BeeChain Network & Data Security Audit — Part 2

**Date:** 2026-12-26  
**Project tested:** Local BeeChain checkout from the ZIP source  
**AI used:** GitHub Copilot SDK in VS Code  
**Auditor name:** [Add your name before sharing]  
**Authorization/scope:** Tests were run only against the Docker network and browser demo on this computer.

## Executive summary

The network's endorsement policy behaved as intended when Org2's peer was stopped: the write was refused, and the peer was restarted. The full Fabric scenario then passed all 20 tests.

Several separate network and data risks were confirmed. In particular, the client can read the laboratory private-key file, an Org2 CA administrator can register a lab-role identity, and a product with a future harvest date or an empty laboratory results object can still be returned as trusted if the remaining checks pass. The same lab identity can also replace a FAIL with a later PASS, after which a valid certificate results in `trusted=true`.

| Severity | Findings |
|---|---:|
| Critical | 0 |
| High | 4 |
| Medium | 4 |
| Low | 0 |
| **Total** | **8** |

This is a local, self-directed audit, not an independent certification. The Docker network was already initialized, so its existing ledger was retained. `docker compose down -v` was deliberately **not** run because it deletes the network's persistent volume and prior ledger data.

## Findings

| # | Severity | File | Lines | Vulnerability | Confidence |
|---|---|---|---|---|---|
| 1 | 🟠 HIGH | `network/enroll.sh`; `network/docker-compose.yml` | `enroll.sh:50`; compose `8-19,161-164` | The shared `/net` volume is made world-readable and mounted into the client. A non-root client process can read the lab private-key file. | 9/10 |
| 2 | 🟠 HIGH | `network/enroll.sh`; `network/docker-compose.yml` | `enroll.sh:14-23`; compose `5-7` | Org2's CA administrator can register a client carrying `beechain.role=lab`; a registered test lab identity was accepted. This undermines role separation between control functions. | 9/10 |
| 3 | 🟠 HIGH | `lib/beechain.js` | `CreateBatch:92-106`; `VerifyProduct:451-505` | A batch harvested in 2030 was accepted, and after a current lab PASS and certificate, `VerifyProduct` returned `trusted=true`. | 10/10 |
| 4 | 🟠 HIGH | `lib/beechain.js` | `RecordLabTest:269-282`; `VerifyProduct:463-470` | A later PASS replaced a FAIL from the same lab identity; the batch became `TESTED` and was verified as trusted after certification. There is no independent review or correction workflow. | 10/10 |
| 5 | 🟡 MEDIUM | `network/enroll.sh`; `network/docker-compose.yml` | `enroll.sh:14-23`; compose `5-7` | Reused/simple bootstrap and enrollment secrets plus HTTP CA enrollment expose credentials to any party able to observe or access the Docker network. | 9/10 |
| 6 | 🟡 MEDIUM | `network/setup.sh`; `network/Dockerfile.chaincode` | `setup.sh:21`; Dockerfile `8` | The peer-to-chaincode-as-a-service connection has `tls_required:false`; chaincode service TLS is not configured, despite peer/orderer TLS being enabled. | 9/10 |
| 7 | 🟡 MEDIUM | `network/configtx.yaml`; `lib/beechain.js` | Channel/application policy; `GetProvenance:442-449` | A retailer can read producer identity, apiary ID, product type, and event history from the shared channel. This is a privacy/design issue, not an authorization bypass under the current public-read model. | 10/10 |
| 8 | 🟡 MEDIUM | `demo/beechain-demo.html` | `refresh`, `assets`, `hist` rendering | User-controlled text is inserted into UI templates using `innerHTML`. A harmless `<b>hello</b>` value was rendered as actual markup. Script execution was not tested; treat this as an unsafe HTML sink and potential DOM XSS if active markup is supplied. | 8/10 |

### Recommendations

1. **Protect private keys:** remove recursive world-readable permissions; separate organization credentials into dedicated mounts/volumes; mount only the exact files each service needs. Never mount CA admin or lab private keys into the client.
2. **Separate authorities:** use separate organizations/CAs and independently administered enrollment for lab, certification, CTAB, and INSSPA. Restrict CA registrar attributes and disable registrar rights for normal operators.
3. **Enforce chronology:** reject harvest dates later than the transaction date; validate sampling and certificate dates against harvest and other evidence dates.
4. **Protect lab result integrity:** require a distinct authorized reviewer and recorded reason/evidence to reverse a FAIL; consider a second laboratory or challenge workflow.
5. **Harden enrollment:** use unique high-entropy one-time enrollment secrets, rotate bootstrap credentials, keep CA endpoints private, and use TLS with certificate verification for all CA traffic.
6. **Enable chaincode service TLS:** configure mutual TLS credentials for the chaincode-as-a-service endpoint and set `tls_required:true`.
7. **Protect business data:** use private data collections or separate channels for sensitive producer and commercial data. Continue public read access only for fields intentionally disclosed to consumers.
8. **Escape UI content:** render user-controlled values with `textContent` or a safe templating layer; do not concatenate untrusted data into `innerHTML`.

## Tests and observed results

### 1. Existing live Fabric scenario

**What I tried:** Ran the repository's network scenario against the already initialized local network after restoring the Org2 peer.

**Expected:** Normal flow, access controls, concurrent stock protection, and recall behavior should pass.

**Observed:**

```text
PASS R1 Producer creates a batch
PASS R2 Transfer to the collection center
PASS R3 Untested batch cannot be certified
PASS R4 Laboratory records PASS
PASS R5 Approved body certifies
PASS R6 Transfer to the packager
PASS R7 Dilution refused (120 kg from 100 kg)
PASS R8 Packager creates the lot
PASS R9 Consumer sees trusted = true
PASS R10 Laboratory cannot certify
PASS R11 Certifier cannot edit the CTAB list
PASS R12 Certifier cannot record a lab test
PASS R13 User without a role is refused
PASS R14 Consumer cannot write
PASS R15 One organization alone cannot approve a transaction
PASS R16 Same stock used twice at the same time: only one lot is created
PASS R17 Both organizations hold the same data
PASS R18 Later lab FAIL removes trust
PASS R19 Recall of the batch reaches the lot (Arabic ID)
PASS R20 Recalled lot cannot be dispatched

20/20 passed on the real network
```

**Assessment:** The endorsement, MVCC conflict, and recall controls exercised by this suite worked. Passing these tests does not address the separate findings above.

### 2. Client access to lab private key

**What I tried:** Listed `/net/org2/lab/msp/keystore` from the client container, then checked readability as UID/GID `65534:65534` without printing key contents.

**Expected:** A client process, especially an unprivileged one, should not be able to read a lab signing key.

**Observed:**

```text
total 4
-rw-r--r-- 1 root root 241 Dec 26 13:49 [private-key filename omitted]
LAB_KEY_READABLE_AS_UNPRIVILEGED
```

**Severity:** High. The key contents were not displayed or copied into this report.

### 3. Org2 administrator registering a lab-role identity

**What I tried:** Used the local CA administrator client to register a temporary identity with the `beechain.role=lab` enrollment attribute.

**Expected:** A test administrator without separate authorization should not be able to create a laboratory identity if role separation is intended to be organizational.

**Observed:** The registration command exited successfully. This confirms that the Org2 administrator can create a lab-role identity. The test identity was not enrolled for a certificate. A revoke request was issued afterward; the CA reported that there were no certificates to revoke, so do not treat that output as proof that the registration record was removed.

**Severity:** High. The test identity and its enrollment state should be reviewed before using this demo network further; the identity was created only for this authorized test.

### 4. Org2 peer outage / endorsement availability

**What I tried:** Stopped `peer-org2`, submitted a producer `CreateBatch` transaction, then started `peer-org2` in a `finally` cleanup step.

**Expected:** If the chaincode definition requires both organizations to endorse, the write should fail while Org2 is unavailable.

**Observed:**

```text
Container beechain-peer-org2-1 Stopped
REFUSED 10 ABORTED: failed to collect enough transaction endorsements
...
Container beechain-peer-org2-1 Started
```

**Assessment:** Pass — the protected behavior worked. Org2 was restored, and all containers were later confirmed running. The test transaction was not committed.

### 5. Future harvest date can lead to `trusted=true`

**What I tried:** Created a batch with harvest date `2030-01-01`, recorded a current-date PASS lab result with normal non-empty results, published the certifier in CTAB, issued a currently valid certificate, and read `VerifyProduct`.

**Expected:** A batch that has not yet been harvested must not be accepted as a real product or shown as trusted.

**Observed:**

```text
AUDIT-PROOF-MY4MEDYS-FUTURE harvest=2030-01-01 results={"moisture":17.8} trusted=true labPassed=true certificate=true
```

**Severity:** High. This is a confirmed false-trust path, not only an input-validation concern.

### 6. Empty lab results can support a trusted verdict

**What I tried:** Created a normally dated batch, submitted `{}` as lab results with status `PASS`, issued a valid certificate, then read the consumer verdict.

**Expected:** Empty evidence should not be sufficient to represent a passing test.

**Observed:**

```text
AUDIT-PROOF-MY4MEDYS-EMPTY harvest=2026-12-26 results={} trusted=true labPassed=true certificate=true
```

**Severity:** High. The contract validates JSON syntax but does not validate lab-result schema or require meaningful fields.

### 7. A FAIL can be superseded by a PASS from the same lab identity

**What I tried:** Submitted FAIL, observed batch state, then submitted PASS as the same lab identity, issued a certificate, and checked verification.

**Expected:** A FAIL should not disappear without a controlled correction/review process.

**Observed:**

```text
AFTER_FAIL FAILED_TEST FAIL
AFTER_PASS TESTED PASS
VERDICT_AFTER_PASS {"trusted":true,"labPassed":true,"validCertificate":true}
```

**Severity:** High. The latest result is authoritative without a second-party challenge.

### 8. Retailer visibility / data exposure

**What I tried:** Queried `GetProvenance` as the retailer role for a test batch.

**Expected:** The test determines whether producer identity and origin details are visible to channel members.

**Observed:**

```text
RETAILER_READS_PRODUCER_DATA {"producerId":"x509::...CN=producer::...CN=ca-org1","apiaryId":"AP-AUDIT","honeyType":"<b>hello</b>","events":3}
```

**Severity:** Medium if producer identity or apiary data is intended to be confidential; otherwise this is expected behavior and should be documented.

### 9. HTML-like input in the browser demo

**What I tried:** Entered `<b>hello</b>` as the honey type in the browser demo.

**Expected:** User data should display as text, not be interpreted as markup.

**Observed:**

```text
visibleText: hello · Beja · apiary AP-07
renderedBoldElements: 1
```

**Severity:** Medium, potential DOM XSS. The test confirms HTML parsing; it did not attempt script execution.

### 10. Browser demo verification controls

**What I tried:** Loaded the demo scenario, verified its correctly certified lot, then tested an uncertified batch, a failed lab result, and a recalled lot.

**Expected:** The baseline demo product should verify; missing certificate, latest FAIL, and recall should produce warnings.

**Observed:**

| Case | Result |
|---|---|
| Demo `L1` before recall | “Verified: origin and quality evidence found” |
| Batch without certificate | “Warning: not verified”; `Valid certificate` false |
| Batch with latest lab FAIL | “Warning: not verified”; `Latest lab test passed` false |
| Recalled `L1` | “Warning: not verified”; status `WITHDRAWN`; `No recall` false |

**Assessment:** Pass for the tested verification cases. Screenshot files are saved in `report/`:

- [Failed-lab warning](./report/network-audit-lab-fail.png)
- [Recalled-lot warning](./report/network-audit-recall.png)

## Test environment, side effects, and cleanup

- The Fabric network was already running. Tests used this existing local network rather than deleting and recreating its volume.
- `docker compose down -v` was **not run**: it would delete saved network ledger data.
- The peer was stopped only for the availability test and was restarted immediately.
- Audit batches, certificates, and events created in the network remain in its ledger. Their IDs use the `AUDIT-*` prefix (including `AUDIT-PROOF-MY4MEDYS-FUTURE` and `AUDIT-PROOF-MY4MEDYS-EMPTY`).
- A temporary CA identity `fakelab-audit` was registered. A revoke request returned successfully but reported no certificates; its registration record may still exist.
- The `http://localhost:8080/beechain-demo.html` instance initially served the `demo` directory as its document root, so its `../lib/beechain.js` request returned 404 and the page failed to initialize. Serving the repository root at `http://localhost:8081/demo/beechain-demo.html` resolved the path and the demo tests ran successfully.
- Before sharing this report, add your name and attach the screenshots captured in the chat if a separate screenshot file is required.
