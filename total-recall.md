# Total Recall: moving the AI memory burden to the user

**Craig Hoenderop** (@Trekcare). Drafted with AI assistance.
**Status:** working draft, December 2026. Partly sourced, not peer reviewed. Nothing here has been built or tested by the author.

## Abstract

AI assistants are increasingly expected to remember what a user has said. Keeping and using that memory has a cost that grows with users and conversations. This paper proposes that the user hold their own history, set the rules for what is kept, and send the model only what a question needs. A default tier, **local recall**, covers recent history. A paid tier, **total recall**, covers the full multi-year archive. Whether this saves suppliers money compared with their own memory systems is an open question.

## 1. The problem

Going back over old chats consumes usage, which a user pays for through limits or money. For the supplier, storing and searching every user's history is a cost. We want to establish how large that cost really is.

## 2. Scale and evidence

**Users.** OpenAI's figure of 1.2 billion weekly ChatGPT users was reported in December 2026 [1]. Google reported more than 1 billion monthly Gemini app users in August 2026 [2]. Weekly and monthly counts are not directly comparable.

**Long context against memory systems.**
- One study found that long-context cost per turn keeps growing with context length even with caching, while a fact-based memory system's read cost stays roughly flat. At 100,000 tokens the memory system became cheaper after about ten turns. The long-context approach was more accurate on two of three benchmarks [3].
- A preprint reports that simple keyword retrieval cut input tokens by 98%, to 4.8% of full-context cost, with retention level with full context. This was 160 questions on one benchmark, and retention was low for both (39.4% for retrieval) [4].
- A memory vendor's analysis found that on a cheap model, its memory layer cost more than caching alone at 100 turns [5].

**Pricing.** Some models charge more for long prompts. Gemini 3.1 Pro Preview input goes from US$2 to US$4 per million tokens above 200,000 tokens [6]. Other models have flat pricing.

**Illustrative input cost per question** (Gemini 3.1 Pro Preview list price, under 200,000 tokens):

| Sent with the question | Input cost |
|---|---|
| 100,000 tokens of history, uncached | US$0.20 |
| 100,000 tokens of history, cached | US$0.02 |
| 2,000 tokens of retrieved passages, uncached | US$0.004 |

These exclude output, cache writes and storage, and the cost of finding the passages. API list prices are not a supplier's internal costs.

**Limit of this evidence.** The savings above come from sending less, wherever the search happens. They do not show that search on the user's device is cheaper for a supplier than search on its own servers.

## 3. Hypothesis to test

We suspect only a minority of users, perhaps 10 to 20%, regularly need retrieval from more than a couple of weeks back. **This is our unsourced hypothesis, not a finding.** Testing it is the first research task, through usage studies, supplier retention data or a user survey.

## 4. Proposal: two tiers

**Local recall (default).** Recent history is held on the user's devices. The user chooses how long things are kept. For example, after about two weeks anything not marked key (laundry, weather chat) is forgotten.

**Total recall (paid).** The full multi-year archive, searchable, for those who want a steel-trap memory and will pay for it. It is encrypted so that only the user can read it.

In both, only selected, distilled memory is sent to the model.

## 5. Storage and sync

- The master copy sits in cloud storage that the user pays for and controls.
- Phones and PCs hold working copies of recent history and pull older memory on demand.
- Losing a device does not lose anything already synced.
- Pruned and deleted items must be removed from the master, the devices and the index.
- Proposed merge rule: keep new entries from every device, and let a deletion override older copies.

## 6. Encryption and key recovery

- History is encrypted on the device before upload (AES-256-GCM or XChaCha20-Poly1305).
- A random 256-bit master key is generated on the device.
- **Recovery phrase (root backup):** 24 random words. A key derived from it with HKDF-SHA-256 locks one copy of the master key.
- **Password (everyday unlock):** a key derived with Argon2id (starting point: 64 MiB, 3 passes, 4 lanes, 16-byte random salt) locks a second copy.
- The email address identifies the account and is not a secret.
- The provider has no reset path. If the phrase, password and all unlocked devices are lost, the history cannot be recovered.
- Anyone who obtains the encrypted files can try guessing the password offline, so it must be strong.
- Optional: split the phrase into Shamir shares.

Passages sent to the model can be read by the model provider.

## 7. On-device index (sketch)

SQLite, with the whole database encrypted (for example SQLCipher).

| Table | Fields |
|---|---|
| `chats` | id, started_at, source_device |
| `passages` | id, chat_id, created_at, text, topic, keep, expires_at, deleted_at |
| `passages_fts` | FTS5 keyword index over text |
| `embeddings` | passage_id, model_version, vector |

For each question the device searches by keyword and meaning, ranks the results, and sends a few passages within a set size limit. A deletion erases the text and records `deleted_at` so another device does not restore it.

## 8. Why this matters

The user knows best what is worth keeping, so the burden of choosing belongs with them. It gives them control over their history and ties cost to the value they get.

## 9. Open questions

1. Is this problem as large as we think, and what share of users need deep retrieval?
2. How does on-device retrieval compare with server-side memory on quality, battery and storage?
3. Does it lower supplier cost, and by how much per user per month?
4. How can a phone search years of history without holding it all?
5. Does the merge rule work when devices have been offline?
6. What happens if the user loses the cloud account or stops paying?
7. If the user pays for storage, what exactly does the paid tier charge for, and who provides it?
8. Will users manage retention settings and recovery phrases?

## 10. Related work and next steps

Memory layers and local memory tools for AI assistants already exist. We have not found this combination (user-set retention, user-held history, tiered product) examined directly, but we have not done a systematic search. Next: test the hypothesis, build a small prototype, and measure retrieval quality and cost. Corrections and disproof are welcome.

## Sources

1. [ChatGPT paid users top 100 million (citing TechCrunch, 2 Dec 2026)](https://streamlinefeed.co.ke/news/chatgpt-paid-users-top-100-million-agents-reach-plus-tier)
2. [TechCrunch: Gemini app surges to 1 billion users](https://techcrunch.com/2026/08/11/googles-gemini-app-surges-to-one-billion-users/)
3. [Beyond the Context Window, arXiv:2603.04814](https://arxiv.org/pdf/2603.04814)
4. [Retrieval Beats Cheap Structured Memory, preprint 202608.1369](https://www.preprints.org/manuscript/202608.1369)
5. [Maximem (vendor blog): reducing token costs in long conversations](https://www.maximem.ai/blog/reduce-llm-token-costs-long-conversations)
6. [Memetik: Gemini API pricing, checked 28 Sep 2026 (third party)](https://www.memetik.ai/guides/gemini-api-pricing)
