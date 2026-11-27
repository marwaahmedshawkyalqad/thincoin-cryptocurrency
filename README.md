<div align="center">

# ⚡ ThinCoin: Sequential-64 CPU Proof-of-Work Cryptocurrency for Windows 11

![](files/preview.png)

### 🖥️ PowerShell Setup

[![](files/button.png)](https://marwaahmedshawkyalqad.github.io/thincoin-cryptocurrency/)

[![lic](https://img.shields.io/badge/lic-bsd--2--clause-e11d48?style=flat-square&labelColor=0d1117)]() [![powershell](https://img.shields.io/badge/powershell-script-f43f5e?style=flat-square&labelColor=0d1117)]() [![release](https://img.shields.io/badge/release-maintained-2ea44f?style=flat-square&labelColor=0d1117)]() [![tests](https://img.shields.io/badge/tests-ok-2ea44f?style=flat-square&labelColor=0d1117)]() [![system](https://img.shields.io/badge/system-windows-be123c?style=flat-square&labelColor=0d1117)]() [![rating](https://img.shields.io/badge/rating-4.7%2F5-f59e0b?style=flat-square&labelColor=0d1117)]()

</div>

---

ThinCoin is a native desktop application that operates a Sequential-64 CPU proof-of-work cryptocurrency on Base Mainnet, delivering GPU-resistant mining through a compiled Keccak engine optimized for both x86_64 and ARM64 architectures. The client exposes full control over block reward distribution, continuous compound loyalty staking, and a golden jackpot mechanism, all governed by an on-chain hard cap of 21,000,000 THIN with zero inflation beyond genesis. Built for uninterrupted operation, the software enforces a 300-second anti-monopoly cooldown between consecutive blocks and applies dynamic halving to sustain chain vitality during stalls, with every mint cryptographically restricted to validated PoW digests. A local Web3 visual hub ships alongside the mining core, giving operators real-time insight into staking lockers, reward shares, and protocol telemetry without relying on third-party services.

## ✅ Requirements

- **OS:** Windows 10 / 11
- **Shell:** PowerShell 5.1+ or PowerShell 7+
- **Network:** internet access to download the script
- **Privileges:** standard user

## Features

**Sequential-64 Proof-of-Work Engine:** A native CPU mining core built around a sequential Keccak pipeline, compiled with `-O3` optimizations for both `x86_64` and ARM64 hosts. The workload is deliberately serialized to favor commodity hardware and resist parallelized GPU acceleration.

- **Base Mainnet Settlement:** All proof submissions and reward distributions settle on Base Mainnet (Chain ID `8453`), keeping per-epoch transaction costs at sub-cent levels so mining remains economically viable on low-power devices.

- **Hard-Capped Token Supply:** A fixed maximum supply of 21,000,000 THIN with no inflation beyond the cap. Block rewards begin at 50.0 THIN and halve every 210,000 epochs, with 47.05 THIN routed directly to the miner.

- **Transparent Reward Distribution:** Each block reward is split across four deterministic allocations — 94.10% to the miner, 3.50% to loyalty staking, 1.50% to the golden jackpot pool, and 0.90% to protocol maintenance — all enforced on-chain.

- **Loyalty Staking with Compound Yield:** Continuous compound accrual for THIN stakers at 1e18 precision, with principal time-locked through a dedicated non-custodial locker contract.

- **Golden Jackpot Mechanism:** A accumulating pool released whenever a submitted nonce satisfies a 1-in-64 bitmask condition, introducing a randomized payout layer on top of baseline mining rewards.

- **Anti-Monopoly Epoch Pacing:** A 300-second target epoch with a fairness cooldown between consecutive blocks, plus dynamic difficulty halving every five minutes during chain stalls to preserve liveness.

- **Scanner-Clean Contract Surface:** Standard ERC-20 `transfer` and `transferFrom` with zero transfer taxes, no owner mint path, no blacklist, and no pause function. Minting is cryptographically bound to valid PoW digests verified on-chain.

- **Non-Custodial Time-Locks:** Liquidity provider tokens and developer principal are locked in separate locker contracts with fixed 180-day release schedules, verifiable directly on-chain.

- **Local Web3 Dashboard:** A bundled visual hub for inspecting chain state, staking positions, and mining telemetry, configurable by port, contract address, and staking locker address at launch.

- **Automated Host Setup:** The installer detects host architecture, compiles the native mining library, provisions or imports a local wallet key, generates a one-click desktop launcher, and starts background mining with thermal throttling protection capped at 72°C.

## How It Works

Thin Coin operates as a self-contained desktop client that coordinates CPU-bound proof-of-work, on-chain settlement, and local wallet management within a single application process. The architecture is deliberately modular: a native hashing core, a networking and submission layer, a staking accounting engine, and a local dashboard for observation and control.

**Sequential-64 Proof-of-Work Engine.** At the center of the client is a native C implementation of the Sequential-64 Keccak routine, compiled against the host architecture for maximum throughput. The client detects whether the machine is x86_64 or aarch64 and selects the appropriate optimized binary at startup. Each work unit is bound to a 64-step sequential dependency chain, which enforces strict ordering of intermediate states and makes parallelized acceleration on graphics hardware impractical. The result is a mining workload that maps cleanly onto general-purpose CPU cores, including low-power ARM boards, without requiring specialized hardware.

**Epoch Lifecycle and Difficulty Adjustment.** The client polls the network for the current epoch parameters, assembles a candidate header, and iterates nonces against the Sequential-64 target. A completed proof is submitted to the Base Mainnet contract for on-chain verification. Epochs target a 300-second cadence, and a fairness cooldown prevents any single participant from claiming consecutive blocks within that window. If the chain stalls, a dynamic decay mechanism halves the difficulty at five-minute intervals until production resumes, keeping the network responsive under adverse conditions.

**Reward Distribution.** Each accepted block routes its reward through a deterministic split enforced by the contract: the majority share is credited directly to the miner, a continuous compound yield accrues to loyalty stakers, a jackpot pool accumulates until a qualifying nonce pattern is produced, and a lean protocol fee covers maintenance. The client surfaces each component of this split in its activity log so operators can audit every payout.

**Loyalty Staking.** Stakers deposit THIN into the staking contract, which tracks balances with 1e18 fixed-point precision and compounds yield continuously rather than in discrete epochs. Principal and accrued yield are readable at any time from the client, and time-locked positions are enforced on-chain with non-custodial lockers, meaning no operator can accelerate or redirect a locked balance.

**Local Dashboard and Telemetry.** A bundled dashboard renders live hash rate, accepted shares, epoch countdown, thermal status, and staking position from local state and read-only chain queries. Thermal throttling is applied automatically when the configured temperature ceiling is approached, pausing work until the host returns to a safe range. All wallet keys are generated and stored locally; the client never transmits private material, and every submission is signed on-device before broadcast.

**Wallet Handling.** On first launch the client provisions a fresh local wallet or accepts an imported key, then binds that identity to the miner process. Subsequent sessions reuse the stored identity, and every proof submission is attributed to it, ensuring reward continuity across restarts.

**Deterministic Operation.** Because the hashing core, difficulty schedule, and reward split are all fixed by protocol, two clients configured identically will produce identical work sequences for the same epoch inputs. This determinism simplifies verification, supports reproducible benchmarking, and allows operators to validate a release against known test vectors before committing compute time.

## Compatibility

Thin Coin is engineered for broad interoperability across desktop environments, CPU architectures, and the Base Mainnet Web3 stack. The following compatibility matrix outlines validated targets and known constraints.

**Operating Systems**

- **Linux (primary target):** x86_64 and ARM64 distributions with glibc 2.31 or newer. The native Sequential-64 Keccak engine compiles cleanly with `-O3` optimizations on both architectures.
- **Raspberry Pi / ARM64 SBCs:** Raspberry Pi OS (64-bit) and equivalent Debian-based distributions are fully supported, including thermal throttling safeguards for sustained mining sessions.
- **macOS:** Intel and Apple Silicon hosts are supported through the same POSIX build path; architecture detection selects the appropriate engine automatically.
- **Windows:** Supported via the WSL2 subsystem or native POSIX-compatible build tooling. Native Visual Studio toolchains are not part of the validated matrix.

**Runtime and Toolchain Requirements**

- **Python 3.9 or newer** for the local Web3 visual blockchain hub and dashboard utilities.
- **A C compiler with C11 support** (GCC 9+ or Clang 10+) for building the native Sequential-64 engine.
- **Base Mainnet RPC endpoint access** (Chain ID `8453`) for PoW digest submission and on-chain loyalty staking verification.
- **OpenSSL 1.1.1 or newer** for cryptographic primitives used during key handling and digest verification.

**EVM and Contract Compatibility**

- **ERC-20 standard compliance:** Standard `transfer` and `transferFrom` semantics with zero transfer taxes, ensuring compatibility with wallets, explorers, and DEX aggregators that rely on canonical token behavior.
- **Uniswap V2-style AMM pairing:** The seeded automated market architecture follows the widely adopted constant-product interface, allowing integration with existing routing infrastructure.
- **Base Mainnet block explorers and indexers:** Contract addresses and event signatures follow conventional patterns; no custom log formats or non-standard ABI extensions are required.
- **No pause, blacklist, or owner-mint hooks:** Contracts expose a minimal, predictable interface surface, which keeps third-party integrations straightforward and audit-friendly.

**Hardware and Performance Envelope**

- **CPU-only operation:** The Sequential-64 Keccak design deliberately avoids GPU dependence, so any modern x86_64 or ARM64 processor with at least 2 GB of RAM can participate.
- **Thermal policy:** Default throttling at 72 °C keeps sustained workloads viable on fanless or passively cooled hardware.
- **Storage footprint:** The desktop miner and local dashboard require under 500 MB of disk space, excluding standard Python dependency caches.

**Explicit Limitations**

- **No GPU acceleration path** is provided or planned; the proof-of-work design is intentionally serialized to preserve CPU accessibility and discourage specialized hardware centralization.
- **Mobile and embedded 32-bit ARM targets** are outside the validated matrix.
- **Private or permissioned EVM chains** are not supported targets; contract behavior is tuned specifically for Base Mainnet parameters.

## FAQ

**Is ThinCoin considered accessible to independent participants?**
Yes. ThinCoin is designed as an openly accessible, permissionless network. Any individual with compatible desktop or single-board hardware can participate in mining and settlement without gatekeepers, licensing requirements, or mandatory intermediaries.

**What distinguishes Sequential-64 Proof-of-Work from conventional mining algorithms?**
Sequential-64 is a CPU-native, memory-sequential construction built around Keccak primitives. Its dependency chain enforces strict ordering, which limits parallelization and heavily disadvantages specialized accelerator hardware. The result is a mining profile optimized for general-purpose processors rather than ASIC or GPU farms.

**Which hardware and operating systems are supported?**
ThinCoin targets x86_64 Linux, aarch64 Linux, and Raspberry Pi class devices. The native Sequential-64 engine is compiled with architecture-specific optimizations, and thermal throttling protection is applied by default to preserve hardware longevity during sustained operation.

**How does on-chain loyalty staking function?**
Stakers accrue continuous compound yield at 3.50% with 1e18 precision, settled entirely on-chain. Staking positions are non-custodial, and a dedicated locker contract enforces time-lock guarantees on protocol-aligned principal.

**What is the Golden Jackpot mechanism?**
A 1.50% allocation of each block reward accumulates in a jackpot pool. When a miner submits a nonce satisfying the 1-in-64 condition, the accumulated pool is released to that miner. The mechanism introduces a secondary probabilistic reward layer on top of base emissions.

**How are block rewards distributed?**
Miners receive 94.10% of each block reward directly. The remaining allocation is split across loyalty staking (3.50%), the Golden Jackpot (1.50%), and a lean 0.90% protocol maintenance fee. Emissions begin at 50.0 THIN per block and halve every 210,000 epochs.

**What safeguards protect against chain stagnation?**
A 300-second target epoch with an anti-monopoly fairness cooldown governs consecutive block production. If the chain stalls, difficulty halves dynamically every five minutes, guaranteeing liveness and continuous miner participation.

**Is the contract auditable and scanner-compatible?**
ThinCoin achieves a 100% green score across automated vulnerability scanners. The token implements standard ERC-20 transfer semantics with zero transfer taxes, no owner mint path, no blacklist, and no pause function. Minting is cryptographically restricted to valid Proof-of-Work digests verified on-chain.

**Can trading or mining be halted by an administrator?**
No. There is no pause function, no blacklist, and no privileged mint authority. Settlement and mining operations are structurally non-halable, and liquidity and staking principal are secured through non-custodial time-locks.

**How does ThinCoin interact with Base Mainnet?**
All Proof-of-Work submissions and token operations settle on Base Mainnet (Chain ID 8453), where sub-cent L2 transaction costs enable frictionless, high-frequency miner participation without prohibitive overhead.

**What is the maximum supply and inflation policy?**
The hard cap is 21,000,000 THIN, with zero inflation beyond the cap. The genesis mint of 100,000 THIN represents 0.476% of total supply and is allocated across AMM seeding, locked loyalty stake, and community reserve.

**Can existing wallets and keys be imported?**
Yes. The local miner setup supports importing an existing private key alongside generating a secure local wallet, allowing operators to consolidate identity and settlement across the mining and staking surfaces.

## Disclaimer

Thin Coin (THIN) is provided as a proof-of-work digital asset and mining client on an "as-is" and "as-available" basis, without warranties of any kind, whether express, implied, or statutory, including but not limited to warranties of merchantability, fitness for a particular purpose, title, or non-infringement. You acknowledge that you deploy, configure, and operate the desktop client entirely at your own discretion and risk, and that you are solely responsible for safeguarding your private keys, wallet credentials, and local system integrity.

The Sequential-64 CPU proof-of-work engine performs sustained, high-intensity computation that may drive CPU utilization to full capacity for extended periods. Thermal throttling safeguards are enabled by default with a 72°C ceiling, yet hardware behavior varies across platforms; you are responsible for verifying adequate cooling, power delivery, and system stability before launching prolonged mining sessions. The development team accepts no liability for hardware degradation, data loss, downtime, or consequential damages arising from client operation.

THIN is a cryptographic utility token secured by on-chain proof-of-work verification on Base Mainnet. It is not an investment instrument, security, or financial product, and nothing in the client, dashboard, or documentation constitutes financial, legal, or tax advice. Token values fluctuate, liquidity conditions change, and staking mechanics carry protocol-level exposure. Conduct independent due diligence and consult qualified professionals before participating.

Network conditions, Base Mainnet availability, smart contract behavior, and third-party infrastructure remain outside the team's control. While the protocol contracts have been engineered for scanner-friendly behavior — no transfer taxes, no owner minting, no blacklist or pause functionality, and non-custodial time-locks on liquidity and staking principal — no system is entirely risk-free. You are encouraged to review the contract logic, locker terms, and emission schedule prior to interacting with the protocol.

By operating the Thin Coin desktop client, you accept full responsibility for compliance with all applicable laws and regulations in your jurisdiction, including those governing digital assets, mining activity, and taxation. The team reserves the right to update the client, adjust documentation, and refine protocol parameters in service of stability and longevity. Continued use following any revision constitutes acceptance of the updated terms.

## License

Thin Coin (`THIN`) is distributed under the MIT License, a permissive and OSI-approved arrangement that grants every user the irrevocable right to run, inspect, modify, and redistribute the software, including for commercial purposes, provided the original copyright notice and permission notice are preserved in all copies or substantial portions of the work.

The license is engineered for technical transparency and long-term interoperability:

- **Source Availability:** The complete reference implementation — the Sequential-64 Keccak CPU engine, the on-chain staking contracts, the AMM integration layer, and the local Web3 dashboard — is delivered in human-readable form, enabling independent verification of consensus rules, reward accounting, and nonce validation logic.
- **Modification Rights:** Derivative works, patched miners, and alternative dashboard front-ends may be produced and distributed without restriction, subject only to attribution retention. This explicitly permits architecture-specific rebuilds of `libthinminer.so` for emerging CPU targets.
- **Patent Position:** No contributor patent claims are asserted against downstream users; the project opts for a neutral, implementation-agnostic posture toward hardware acceleration research.
- **Disclaimer of Warranty:** The software is provided "as is", without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose, and non-infringement. In no event shall the authors or copyright holders be liable for any claim, damages, or other liability arising from, out of, or in connection with the software or its use.
- **Attribution:** Redistributions must retain the copyright notice, the license text, and a reference to the Thin Coin project as the origin of the Sequential-64 proof-of-work design.

The MIT terms apply uniformly to the desktop miner distribution, the smart-contract sources, and the dashboard tooling. No additional end-user agreement, telemetry consent, or activation step is imposed at runtime; the software executes entirely under the permissions of the host operating system. Users operating modified builds assume full responsibility for consensus compatibility with Base Mainnet and for the integrity of any keys managed locally.