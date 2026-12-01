# Complementary Material — Formal Verification of "Cryptographic Token Chaining for Multi-Domain Cloud Workload Authentication and Provenance"

This package contains the Tamarin models used to formally verify the cryptographic protocol proposed in the aforementioned article, together with the instructions and tooling to reproduce the results.



## 1. Overview

The analysis verifies the following properties:
* **sanity checks**: the setup phase and the full protocol can run as expected;
* **non-injective agreement**: whenever a principal commits to a received message apparently from `B`, then `B` has previously sent it;
- **injective agreement**: non-injective agreement plus freshness, i.e., each commit run is unique, ruling out replay attacks;
- **cross-domain replay resistance** (only in the cross-domain version of the protocol): a malicious authorization server cannot replay a valid JWT authorization grant token toward a third authorization server.



## 2. Package contents

| File / Directory         | Description |
|--------------------------|-------------|
| `single.spthy`           | Tamarin model of the **single-domain** version (`SingleDomain_v1_0`). |
| `cross.spthy`            | Tamarin model of the **cross-domain** version (`CrossDomain_v1_0`). |
| `launch_tamarin.sh`      | Helper script that launches the Tamarin interactive server. |
| `cross/`                 | Per-lemma proof logs produced on the single-domain model. |
| `single/`                | Per-lemma proof logs produced on the cross-domain model. |



## 3. Prerequisites

* **Tamarin Prover**: the analysis was carried out with **Tamarin v1.12.0** in interactive mode. See the [installation instructions](https://tamarin-prover.com/install.html);
* **Hardware**: the analysis was run on a Dell Inc. Latitude 7440 running Ubuntu 24.04.4 LTS over a 13th Gen Intel® Core™ i7-1370P × 20 with 32,0 GiB of memory.



## 4. Reproducing the results

Before reproducing the analysis, please note the following:
* the sanity check lemmas (`exists-trace`) are reachability properties and does not concern security. Therefore, to speed up their verification, we recommend replacing insecure-channel facts (`In`/`Out`) with secure-channel facts (`In_S`/`Out_S`); this greatly reduces the search space. Since sanity checks only establish that the protocol can run, the nature of the channels does not affect their meaning. **Remember to restore the insecure channels before verifying the agreement and replay lemmas**, which must hold against a Dolev-Yao attacker in full control of the network;
* the verification of lemmas in the cross-domain model may consume some GiB of memory. We recommend monitoring memory with commands such as `watch -n 5 free -m` and, if available memory drops below ~1 GiB, move to a machine with more memory before a proof is interrupted. If your resources are scarce, the [`tamarin-rs`](https://github.com/kmilner/tamarin-rs) reimplementation of Tamarin's proof engine is an (unofficial) much efficient and faster drop-in alternative for proving these models.

To reproduce the analysis, from the package directory:
1. run `./launch_tamarin.sh`;
2. open `http://localhost:8085` in a browser;
3. select the theory of interest (`SingleDomain_v1_0` or `CrossDomain_v1_0`);
4. click on the lemma you want Tamarin to verify (verification usually requires a few seconds, at most a minute).



## 5. Expected results

All lemmas hold in both models.
