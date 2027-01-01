## Brickell Technologies

Brickell Technologies, LLC is an offensive security firm based in Miami, Florida. We test networks, applications, APIs, mobile apps and cloud environments by hand, and the people who scope an engagement are the same people who do the testing. Clients get the attack path, the evidence behind it, and a retest once the fixes ship.

### What we do

- **Penetration testing.** Network, web application, API, mobile and internal testing, done manually.
- **Vulnerability assessments.** Full-estate scanning followed by a human review that removes false positives and ranks what's left by what an attacker would actually reach first.
- **Endpoint security.** CrowdStrike Falcon deployment, policy tuning and legacy antivirus migration. We're a CrowdStrike partner.
- **Cloud security.** AWS, Azure, GCP and Kubernetes reviews that follow IAM privilege-escalation paths instead of stopping at a benchmark score.
- **CI/CD and pipeline security.** Testing what a pull request can make your build system do, then hardening it.
- **AI and LLM security testing.** Prompt injection, tool abuse and cross-tenant retrieval leaks in LLM features, agents and RAG systems.
- **Compliance readiness.** Gap assessments and testing evidence for SOC 2, HIPAA, PCI DSS, CMMC and NIST 800-171. Readiness only; we don't audit our own work.

### Research

We look for vulnerabilities in widely used open-source software, report them privately to the maintainers, and publish a write-up once a fix is available.

| CVE | Project | Severity | Write-up |
|---|---|---|---|
| CVE-2026-160887 | Pangolin | Critical | [Five-second rule: cross-resource session reuse in Pangolin](https://brickell-tech.com/blog/pangolin-session-cache-cross-resource-bypass-cve-2026-160887) |
| CVE-2026-122311 | Kyverno | Critical | [A namespaced Kyverno policy could take over the cluster](https://brickell-tech.com/blog/kyverno-namespaced-cel-policy-path-traversal-cve-2026-122311) |
| GHSA-rcxf-p9vr-pqpq (no CVE yet) | Liqo | Critical | [Plus one: extra Kubernetes groups in Liqo peering certificates](https://brickell-tech.com/blog/liqo-csr-extra-groups-ghsa-rcxf-p9vr-pqpq) |
| GHSA-w92q-9g55-f4r2 (no CVE yet) | Pangolin | High | [Double booked: two Pangolin organizations, one hostname](https://brickell-tech.com/blog/pangolin-cross-org-hostname-collision-ghsa-w92q-9g55-f4r2) |
| GHSA-f9fr-gp36-h528 (no CVE yet) | Kestra | High | [Prefix not found: pre-auth RCE in Kestra behind a context path](https://brickell-tech.com/blog/kestra-context-path-auth-bypass-ghsa-f9fr-gp36-h528) |
| GHSA-vcqg-wx36-5j6j (no CVE yet) | openHAB | Medium | [One parser out of eleven: unauthenticated XXE in openHAB's Sonos binding](https://brickell-tech.com/blog/openhab-sonos-binding-xxe-ghsa-vcqg-wx36-5j6j) |
| CVE-2026-155284 | Immich | High | [Bring your own state: Immich OAuth account takeover](https://brickell-tech.com/blog/immich-oauth-state-cookie-account-takeover-ghsa-7j23-rprg-3g5q) |
| CVE-2026-123802 | SuperTokens | High | [SuperTokens SAML accepted assertions issued to other service providers](https://brickell-tech.com/blog/supertokens-saml-audience-bypass-cve-2026-123802) |
| CVE-2026-91182 | Open Cluster Management | Low | [OCM's gRPC broker authorized one cluster and wrote to another](https://brickell-tech.com/blog/open-cluster-management-grpc-broker-cve-2026-91182) |
| GHSA-cwq8-r97g-9cvh, GHSA-43xx-6crf-23mc, GHSA-hqq3-8w38-vh5v (CVEs pending) | SuperTokens | High | [SuperTokens dashboard admins restriction bypassed with a query string](https://brickell-tech.com/blog/supertokens-dashboard-admins-query-string-bypass) |
| CVE-2026-110720 | HashiCorp consul-k8s | Critical | [A ServiceAccount name was enough to become Consul admin](https://brickell-tech.com/blog/consul-k8s-cross-namespace-acl-bypass-cve-2026-110720) |
| FZ-2026-008 (no CVE) | Firezone | Not scored | [Firezone Gateways trusted the proxy IPs Clients sent them](https://brickell-tech.com/blog/firezone-gateway-proxy-ip-bypass-fz-2026-008) |
| CVE-2026-114615 | Authlib | High | [A leading newline bypassed Authlib's JWT algorithm confusion fix](https://brickell-tech.com/blog/authlib-algorithm-confusion-incomplete-fix-cve-2026-114615) |
| CVE-2026-105937 | Apache Pulsar | High | [Reading another tenant's messages through an Apache Pulsar shadow topic](https://brickell-tech.com/blog/apache-pulsar-shadow-topic-cross-tenant-cve-2026-105937) |
| CVE-2026-112947 | Vite | Medium | [Reading past Vite's server.fs boundary through a WebAssembly error](https://brickell-tech.com/blog/vite-wasm-instance-fs-bypass-cve-2026-112947) |
| CVE-2026-110779, CVE-2026-110780 | Netatalk | Medium | [Two memory-safety bugs in Netatalk's Spotlight RPC](https://brickell-tech.com/blog/netatalk-spotlight-cve-2026-110779-cve-2026-110780) |
| CVE-2026-96615 | NGINX Gateway Fabric | High | [Cross-namespace agent impersonation in NGINX Gateway Fabric](https://brickell-tech.com/blog/nginx-gateway-fabric-agent-impersonation-cve-2026-96615) |
| CVE-2026-85184 | @fastify/middie | Critical | [@fastify/middie auth bypass with absolute-form requests](https://brickell-tech.com/blog/fastify-middie-auth-bypass-cve-2026-85184) |
| CVE-2026-41992 | GNU gzip | Medium | [Incomplete fix in gzip's LZH decoder](https://brickell-tech.com/blog/gzip-incomplete-patch-cve-2026-41992) |

We don't charge open-source projects for this work. [What we owe open source, and the 16 projects that fixed what we found](https://brickell-tech.com/blog/thank-you-open-source-maintainers-2026) explains why and lists how long each project took to ship its fix.

We also write for the people buying security work:

- [Does SOC 2 require a penetration test?](https://brickell-tech.com/blog/does-soc-2-require-a-penetration-test)
- [How much does a penetration test cost?](https://brickell-tech.com/blog/how-much-does-a-penetration-test-cost)

We cover security news too:

- [NemesIIS (CVE-2026-142748): What to Patch, Check and Rotate on IIS Servers](https://brickell-tech.com/blog/nemesiis-iis-aspnet-rce-cve-2026-142748)
- [Java4Shell (CVE-2026-114938): Check the JDK, Then Check the CPU](https://brickell-tech.com/blog/java4shell-openjdk-base64-rce-cve-2026-114938)
- [NGINX2Root (CVE-2026-123007): Which nginx Configurations Are Exposed](https://brickell-tech.com/blog/nginx2root-cve-2026-123007-nginx-rce)
- [PHP2Shell (CVE-2026-109618): The October Patch Wasn't the Last One](https://brickell-tech.com/blog/php2shell-cve-2026-109618-patch-again)
- [The December Crypto Warnings: What's Confirmed and What to Test](https://brickell-tech.com/blog/post-quantum-cryptography-warnings-how-to-test-december-2026)
- [Under three hours: ARTEX and the past month in security](https://brickell-tech.com/blog/artex-ai-attack-framework-fbi-warning-november-2026)

Everything we publish is on the [Brickell Technologies blog](https://brickell-tech.com/blog).

### Certifications

GXPN, GMOB, CSAP, CySA+, Security+, CEH, eCPPT and eJPT.

### Get in touch

We work on site across Miami, Fort Lauderdale and West Palm Beach, and remotely worldwide.

- Website: [brickell-tech.com](https://brickell-tech.com)
- Email: [contact@brickell-tech.com](mailto:contact@brickell-tech.com)
- Start a conversation: [brickell-tech.com/contact](https://brickell-tech.com/contact)
