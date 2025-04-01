Logbook that contains thinking, discussions, pains, joys, events, and experiences that happen while working on this project. It is supposed to be a kind of [Stream of consciousness](https://en.wikipedia.org/wiki/Stream_of_consciousness) that can later be searched, linked to or reviewed. It may also be used as a very informal decision log.

## 2025-04-01

By @ch1bo

- Want to establish a logbook to put notes for this project
- Rendering into the `mdbook` like I started doing for `cardano-blueprint` seems useful too
- Hower, using the Github wiki as a logbook is producing less noisy commits on the main repository
- The github wiki is also a repository we can add as a submodule, i.e.
    ```
    git submodule add wiki git@github.com:cardano-scaling/eutxo-l2-interop.wiki.git
    ```
- Then, symlinking the the `logbook.md` into `book/` and adding it to `SUMMARY.md` does the trick
- Now, only `nix` is choking on submodules (as always)
- Found the idea of tracking the submodule as a flake input online in this thread https://discourse.nixos.org/t/get-nix-flake-to-include-git-submodule/30324/16
- Now, we track the submodule commit also in the `flake.lock`, but at least the `nix build` works as-is.

## 2025-03-25

By @ch1bo

- Re-read the research paper and started a summary in the technical report
- Approach is quite "ad-hoc" indeed and borrows on generalization of HTLCs being similar "two-step commit schemes"
- Relevant other paper [SoK: Communication Across Distributed Ledgers](https://eprint.iacr.org/2019/1128) which focuses on cross chain communication, but establishes as generic model: "A generic CCC protocol consists of three main phases: commit (on X), verify (and commit on Y ), and an optional abort"
- Could improve some terminology around "utxo addresses" which seem to be rather "output references"
- Wrap + perform is basically a two stage commit similar to the above
- Script continuity of verify-perform? What if L2 closes? Need intermediaries ensure continuity somehow "on top" of running the L2 ledger?
- UTxO and UTxOma should be "embeddable" into EUTxO protocol for ad-hoc ledgers - as they do not require general scriptability
- Verifying the transaction on "wrap" sounds like side-stepping the EUTxO ledger? i.e. simulate a script context with outputs as they would on perform
- Mint tokens on wrapping -> why not on perform? to avoid burning in case of dispute
- Setting a dispute flag on the wrapped UTxO would rather be another state of the protocol!?
- What if liveness of L2s break?
- The biggest open questions remain:
  - How to collateralize NFTs?
  - How to generically wrap script UTxOs without side-stepping EUTxO ledger?
  - How to ensure script continuity of wrap + perform steps (without minting tokens ourselves; what if L2 closes)?
