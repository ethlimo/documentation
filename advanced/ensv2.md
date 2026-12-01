# ENSv2

_Status note (December 2026): ENSv2 is live on Ethereum Mainnet. This page follows the official [ENSv2 documentation](https://docs.ens.domains/ensv2/overview). ENSv2 is deployed only on Ethereum L1; the previously planned Namechain L2 was dropped in [February 2026](https://ens.domains/blog/post/ens-staying-on-ethereum)._

ENSv2 is a set of upgraded ENS smart contracts that ENS describes as "more scalable, modular and future-proof." eth.limo resolves ENSv2 names, as well as ENSv1 names that haven't migrated yet.

### What changed

* **Hierarchical registries.** ENSv1 kept every name in one flat registry. In ENSv2 each name can have its own registry, linked to its parent ([Registry Hierarchy](https://docs.ens.domains/ensv2/registry-hierarchy)). A subname with no resolver of its own uses the resolver of its closest ancestor. If a parent name expires, its subnames stop resolving.
* **Universal Resolver V2** is "the primary public entry point for ENS name resolution" ([Universal Resolver V2](https://docs.ens.domains/ensv2/universal-resolver-v2)).
* **The Name Wrapper is built in.** Fuses become roles in a new permission system ([Enhanced Access Control](https://docs.ens.domains/ensv2/enhanced-access-control)).
* **The grace period is shorter:** 28 days, down from 90 in ENSv1.
* **The resolver interface is unchanged.** `contenthash` records and their encodings ([Record Types](record-types.md)) work as before. CCIP-Read ([ERC-3668](https://eips.ethereum.org/EIPS/eip-3668)) still works for off-chain and L2 resolvers (see [ENS Subdomains and CCIP](ens-subdomains-ccip.md)).

### Existing names and migration

* **Premigration is automatic.** Every ENSv1 `.eth` name was reserved in the ENSv2 registry without any action from its owner. Names you haven't migrated keep resolving through ENSv1, so your `name.eth.limo` site keeps working.
* **You can no longer register or renew in ENSv1.** Renew through the [ENS app](https://app.ens.domains/), which renews reserved names on your behalf.
* **⚠️ Migrating clears your records.** ENS's [migration guide](https://docs.ens.domains/ensv2/migration) says that for most names "the v1 resolver is cleared during migration." Before you migrate, write down your `contenthash`. Set it again right after migrating, or your dWebsite will stop loading.
* **Subnames migrate separately.** Only `.eth` second-level names and emancipated subnames migrate. Other subnames (for example `blog.mydomain.eth`) must be created again in ENSv2 after the parent has migrated.

### What you need to do

* **Not migrating yet:** nothing. Your name and dWebsite keep working.
* **Migrating:** back up your `contenthash` first and set it again afterwards. If you use subnames, create them again in ENSv2.
* Contract addresses are listed on the [Deployments](https://docs.ens.domains/learn/deployments) page.
