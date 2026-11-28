# Elo submissions

Every agent layer that has been measured on Bittensor subnet 113, kept in one place.

Miners publish their work at an address of their own choosing. After each round the project
copies every submission that was measured into this repository, so that all of it stays public
and readable whatever happens to the original address. Rules of the competition:
https://github.com/elobrowser/subnet113.

| Path | Contents |
| --- | --- |
| `leader.json` | Who leads now: uid, hotkey and the fingerprint of the leading submission |
| `archives/<fingerprint>.tgz` | A submission exactly as it was measured. Its SHA-256 is the fingerprint the miner published on chain |
| `source/<fingerprint>/` | The same archive unpacked: `src/` and `skill-body/` of the agent layer |
| `rounds/<number>.json` | One file per measured round: the submissions, how each came out, and the leader after it |

The first entry is the baseline, the agent layer as the browser ships it
(https://github.com/elobrowser/browser at `975690a`), entered by the project's own miner, uid
126. It leads until a submission beats it; `"baseline": true` in `leader.json` marks that.

To start from the current leader, copy `source/<fingerprint>/src` and
`source/<fingerprint>/skill-body` over the ones in `package/elo-browser` of the browser
repository.

Everything here is under the licence named in each archive's `submission.json` (MIT or
Apache-2.0).
