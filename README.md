# The Dr.daiP Method for AI Leadership

**A Muse skill for running multiple AI agents as an organization, not as a pile of prompts.**

**複数のAIを、指示文の寄せ集めではなく組織として率いるための Muse スキル。**

The full method is in [SKILL.md](SKILL.md). The English text is authoritative; the Japanese text runs in parallel. ／ 正文は [SKILL.md](SKILL.md) で、英語を正文とし、日本語は併記とする。

Once several AI agents do real work for you every day, the bottleneck is no longer what each agent can do. It is the organization around them: who drafts and who checks, how decisions are made and actually applied, how delegated work is followed to delivery, how stalls get noticed, how each agent's working knowledge stays accurate as it grows, and how usage is paced against the budget. This skill sets out that organizational layer as principles, each paired with a concrete operating form.

複数のAIが毎日実務を担うようになると、ボトルネックは個々のAIの能力ではなくなる。起案と確認を誰が担うか、決定がどう下され実際に適用されるか、委嘱した仕事が届くまでどう追うか、停滞にどう気付くか、各AIの作業知識が膨らんでも正確さを保てるか、使用量を予算に照らしてどう均すか、という組織の側に移る。本スキルは、この組織の層を原則として示し、各原則に具体的な運用の形を対で付けたものである。

## Contents ／ 収録物

- [SKILL.md](SKILL.md) — the method itself: roles and supervision, meeting discipline, delegation and stalls, priority and allocation, maintaining memory, verification, instructions to subordinates, and the ledgers. ／ 方法の正文（役割と監督、会議の作法、委嘱と停滞、優先順位と配分、記憶の維持、検証の作法、部下への指示、記録の台帳類）。
- [reference/chain-registration.md](reference/chain-registration.md) — the form for registering a production chain: stages, evidence, and stall rules. ／ チェーン登録の形式見本。
- [reference/decision-ledger.md](reference/decision-ledger.md) — the form of the decision ledger. ／ 決定台帳の形式見本。
- [reference/instruction-example.md](reference/instruction-example.md) — a worked example of a self-contained instruction. ／ 完結した指示の実例。
- [reference/stop-shelf.md](reference/stop-shelf.md) — the form of the stop shelf: what was stopped, why, and its restart condition. ／ 停止台帳の形式見本。

## Companion skill ／ 対のスキル

- [congestion-control](https://github.com/m15079hn/congestion-control) — the *mechanism* layer: measuring host congestion, capping concurrent work, and stopping and resuming safely. This skill is the *organization* layer above it. ／ 機構の層は congestion-control、本スキルはその上の組織の層である。

## License ／ ライセンス

MIT. See [LICENSE](LICENSE). The SKILL.md format is shared with Claude Code and other agent runtimes, so this method can be used there as well. Nothing here depends on a specific model, vendor, or tool. ／ SKILL.md 形式は Claude Code や他のエージェント基盤とも共通であり、特定のモデル・提供元・道具には依存しない。
