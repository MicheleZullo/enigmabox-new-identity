# enigmabox-new-identity

This repository provides an automation utility designed to programmatically rotate cryptographic network identities within the cjdns routing protocol layer on Enigmabox hardware routing platforms. The script automates the generation, secure assignment, and configuration reload of asymmetric key pairs (Public-Key, Private-Key) and their corresponding IPv6 host addresses.

The execution architecture relies on deterministic parsing of configuration structures to perform hot-swapping of core cryptographic assets without violating localized routing security parameters.

## Key Architecture Advantages

- **Automated Identity Rotation:** Replaces manual configuration state editing with a centralized python routine, minimizing human error during cryptographic asset provisioning.
- **Cryptographic Synchronization:** Generates and simultaneously maps new Public-Key, Private-Key, and localized cjdns-encapsulated IPv6 routing boundaries.
- **Deterministic Token Replacement:** Standardizes tokenized string mapping within core platform configuration directories to ensure strict idempotency during system execution.

## Prerequisites

The script requires direct terminal access on the target routing hardware device. Verify system-level Python interpreter accessibility prior to execution:

```bash
python --version
```

## Installation and Execution

1. Establish a secure remote shell connection (SSH) to the target platform and transfer the orchestration utility:
   ```bash
   # Execute locally to stage the script
   git clone https://github.com
   ```
2. Deploy the core script directly onto the device node filesystem hierarchy.
3. Execute the script with administrative routing privileges:
   ```bash
   python ebox-newid.py
   ```

## Operational Lifecycle and Propagation

When executed, the utility initiates three sequential technical execution phases:

- **State Discovery and Keygen:** The routine securely targets the localized crypto-engine to generate an isolated, structurally sound cjdns asymmetric identity set.
- **Config Ingestion and Manipulation:** The internal engine parses the global device routing matrix, overrides legacy public/private nodes, and binds the updated IPv6 network boundary.
- **Network Convergency and Propagation:** The platform enforces a localized stack reset to flush routing caches and establish connection hooks with the new cryptographic handshake footprint. *Note: Expect a deterministic convergence delay (approximately 30 minutes) while network peer tables update across the cjdns topology.*

## Operational Warning and Contingency

- **Peer Re-Authentication:** Host identity rotation alters the global ingress network layer. All inbound connection topologies must be manually updated with the new cryptographic footprint to maintain structural integrity.
- **State Preservation:** It is highly recommended to execute a full structural configuration snapshot (backup) prior to initializing key rotation procedures.

## License

This project is licensed under the MIT License. It is free to adapt for advanced network engineering experiments, security analysis, and portfolio deployment.
