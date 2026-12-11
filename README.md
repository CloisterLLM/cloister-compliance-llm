# Cloister Compliance LLM

**Security-hardened private document & LLM workspace** based on upstream [AnythingLLM](https://github.com/Mintplex-Labs/anything-llm) (MIT License), with transitive dependency CVE remediation, hardened deployment defaults, and Trivy verification.

> **Attribution & Notice:** Cloister Compliance LLM is an independent security-hardened distribution derived from AnythingLLM under the MIT License (see `LICENSE` and `NOTICE.md`). It is not affiliated with, sponsored by, or endorsed by Mintplex Labs Inc.

## Security Hardening Applied
- Applied security `resolutions` across `server/`, `collector/`, and `frontend/` (`proxy-addr`, `axios`, `undici`, `ws`, `tar-fs`, `protobufjs`, `dompurify`, `js-yaml`, `lodash`, `minimatch`, `multer`, `mysql2`, `sharp`, `@xmldom/xmldom`, `@modelcontextprotocol/sdk`, etc.).
- Removed unhardened legacy `cloud-deployments/` IaC templates containing High AWS/K8s/Helm misconfigurations.
- Excluded runtime-generated keys (`server/storage/`) from version control and documented unfixable upstream transitive advisories & UI placeholder strings in `.trivyignore.yaml`.
- Rebranded to **Cloister Compliance LLM**.

## Quick Start
```bash
PUPPETEER_SKIP_DOWNLOAD=true yarn setup
cd frontend && yarn build
```


## Compliance Roadmap

Cloister Compliance LLM is the foundation for CloisterLLM's local, air-gappable compliance services platform—designed to keep regulated documents, audit evidence, and LLM inference strictly on-device with zero external data leakage.
