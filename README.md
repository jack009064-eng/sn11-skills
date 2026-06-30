# SN11 Skill Packs

TrajectoryRL (Bittensor Subnet 11) miner SKILL.md variants and pre-built `pack.json` files.

## Raw URLs

Replace `main` with your branch if different.

| Variant | SKILL.md | pack.json |
|---------|----------|-----------|
| 1 | [1.md](https://raw.githubusercontent.com/jack009064-eng/sn11-skills/main/1.md) | [packs/1/pack.json](https://raw.githubusercontent.com/jack009064-eng/sn11-skills/main/packs/1/pack.json) |
| 2 | [2.md](https://raw.githubusercontent.com/jack009064-eng/sn11-skills/main/2.md) | [packs/2/pack.json](https://raw.githubusercontent.com/jack009064-eng/sn11-skills/main/packs/2/pack.json) |
| 4 | [4.md](https://raw.githubusercontent.com/jack009064-eng/sn11-skills/main/4.md) | [packs/4/pack.json](https://raw.githubusercontent.com/jack009064-eng/sn11-skills/main/packs/4/pack.json) |
| t1 | [t1.md](https://raw.githubusercontent.com/jack009064-eng/sn11-skills/main/t1.md) | [packs/t1/pack.json](https://raw.githubusercontent.com/jack009064-eng/sn11-skills/main/packs/t1/pack.json) |
| t2 | [t2.md](https://raw.githubusercontent.com/jack009064-eng/sn11-skills/main/t2.md) | [packs/t2/pack.json](https://raw.githubusercontent.com/jack009064-eng/sn11-skills/main/packs/t2/pack.json) |

## Pack hashes

| Variant | SHA256 |
|---------|--------|
| 1 | `8c605a51592e39de2ef7123854056a4909b502e9d0f19feb64911c3f2d514f0a` |
| 2 | `afdb057cdf4593efb3b99016afad1429d010fda5ab6222b544be515b9dce79a6` |
| 4 | `4a4bb3cdcf18aa64f6a077bd7307918ad90d776f36e5daf92c0ae6689cb3e447` |
| t1 | `9988c5a49f646ea1140ece13584951229de2f52e5b2ddc896a697f2bb022f05d` |
| t2 | `5a2a8fbbd1025c3bed46713077f58bb245c992c32c67700c0e4eef5332b92b65` |

## Submission

Primary channel (recommended): `trajectoryrl-miner web-submit pack.json` — platform hosts the pack.

Legacy self-host: upload `pack.json` to any public HTTP URL (including GitHub raw), then use the raw URL above.

## Notes

- `3.md` was excluded — it leaks harness/verifier terminology and fails local pre-check.
- Built against [trajectoryRL/trajectoryRL](https://github.com/trajectoryRL/trajectoryRL) Season 1 schema.
