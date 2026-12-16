# Node-Decision Annotation Interface — HCI trajectories

Fork of [handoff-annotation](https://github.com/Sophie508/handoff-annotation), sibling to
[handoff-annotation-gpu](https://github.com/Sophie508/handoff-annotation-gpu), pointed at a
different dataset: the 5-task HCI trajectory snapshot from `handoff_bench`'s
`tree_construction` branch (`tree_construction_files/hci_traj/collected_2026_10_24`,
codex exec / gpt-6-astra), after same-parent same-type sibling merging (173 merged nodes
across 5 trees) and bilingual plain-language gloss authoring. Like the GPU fork, this skips
the preference-parameter quiz and goes straight to independent CONTINUE / STOP / ESCALATE
labeling of decision points, with optional voice rationales. Fully static — answers and
recordings stay in the annotator's browser and leave only as a downloadable zip.

**Open points not yet settled:**
- No luna/sonnet machine labels exist for this dataset yet, so `luna_label`/`sonnet_label`
  will be blank in every export until that labeling pass is added.
- Unlike the GPU fork, these 5 trees were never normalized to one shared node-type taxonomy
  at data-authoring time — each task's own codex agent invented its own ad-hoc type
  vocabulary (42 distinct raw labels total). `node_type` in the data keeps each node's own
  original label; the tree diagram's color legend groups those 42 labels into 14
  presentation-only buckets (see `RAW_TYPE_BUCKET` in `app.js`) — this grouping is a judgment
  call, not confirmed with a collaborator.
- **Item selection in `data/subset.json` is a DRAFT, not yet confirmed with Sophie**: 4
  nodes/tree cap, depth≥2, balanced across the 14 type buckets (same spirit as the GPU fork's
  selection, adapted to this dataset's different taxonomy) — purely so the interface is
  testable end-to-end. The real selection policy still needs to be decided.
- One node (`author_profile` in `h3_confirmation_timing`) originally had raw evidence
  containing an uninvolved third party's personal information (name, email, LinkedIn,
  university, supervisor names, photos), incidentally scraped because their GitHub username
  resembled the paper's actual author (confirmed unrelated by the next node,
  `author_mismatch`). That raw evidence has been redacted and replaced with a note — unlike
  file paths/hashes/raw IDs elsewhere, which are left in raw fields untouched per the GPU
  fork's established convention.

Live: https://sophie508.github.io/handoff-annotation-hci/
