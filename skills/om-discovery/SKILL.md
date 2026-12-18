---
name: om-discovery
description: >
  Full playbook for hosted Om MCP. Highlight the live omtx.ai products: LULA
  scoring, Discovery with AS-MS, Om-RL model evaluation, Diligence, Om
  Accessible Space, molecule ordering, and ZenCloud scientific sessions. Also
  covers Vibe video, Wallet Credits, and quote-then-confirm rules. Adaptyv,
  A-Alpha Bio, and my genome are not ready; do not treat them as available.
  Use when connecting to https://agents.omtx.ai/mcp or the user mentions Om,
  OMTX, LULA, Discovery, Om-RL, Diligence, ZenCloud, BoltzGen on Om,
  BindCraft2 on Om, merging top hits across a multi-job LULA batch, or
  ordering molecules.
---

# Om Discovery

This skill is the customer playbook for hosted Om MCP. Lead with the live
omtx.ai products: **LULA**, **Discovery**, **Om-RL**, **Diligence**,
**Om Accessible Space**, **ordering molecules**, and **ZenCloud**. Do not
invent prices, scores, binder labels, or order IDs. Call Om tools and report
what they return.

## Not ready yet

These product lines are **not customer-available**. Do not treat them as a live
product path:

- Adaptyv (`adaptyv_*`)
- A-Alpha Bio (`aalphabio_*`)
- my genome (`my_genome_*`)

If the user asks for any of those, say they are coming soon. Offer a live
omtx.ai path instead: LULA scoring, Discovery, Om-RL, Diligence, ZenCloud, or
molecule orders.

## Connect

Hosted MCP URL:

```text
https://agents.omtx.ai/mcp
```

Auth is OAuth in the client. Om asks for **email only**. Do not paste an API key
into MCP config.

If the MCP is not attached: add that URL, complete browser login, restart if
tools are missing, then call `om_status`.

If a hosted call reports an authentication failure, complete email-only OAuth
again for that same connection, restart its MCP connection, and verify with
`om_status`. Keep the authorized account. Do not substitute an API key or
another account to bypass a failed customer OAuth check.

For a configured Codex MCP server, use its actual configured name:

```bash
codex mcp login --scopes email <configured-server-name>
```

Replace the placeholder before running the command.

Cursor: desktop only. Do not claim Cursor on the web or Cursor Agents.

## Money and safety

Keep these rules for every paid path:

- Quote first. Show the Wallet Credits total from the tool. Wait for an explicit
  confirm of **that total** before any order tool or ZenCloud reservation.
- Chat-only words such as "ok", "go", or "proceed" are not enough unless the
  user confirmed the quoted total (and shipping address when shipping).
- Physical molecule orders are separate from Discovery validation data.
- Do not invent LULA scores, prices, or binder/non-binder labels.
- A LULA score ranks molecules within one protein's run only. Never compare
  score values between proteins or runs, and never read one as a probability
  of binding. Report ranks, not score values.
- Add Wallet Credits only with Pay now (`wallet_pay_now_link`) or Pay later
  (`wallet_pay_later_invoice`), after the user's exact approval sentence.
  Follow Case 16 for amounts, purchaser details, quotes and retries.
- A link or invoice is not payment. Credits arrive only after payment clears;
  confirm with `credits_get` before saying credits were added.
- Prefer LULA-2 for hosted scoring unless the user asks for LULA-1.

## Core omtx.ai products — highlight these

| Product | What it is | Start with |
| --- | --- | --- |
| LULA | Score a protein against Om Accessible Space, or one SMILES across a protein panel | `lula2_score`, `lula2_proteome_score`, `lula2_residue_map` |
| Om Discovery Launch | Fixed `$6,250` package: start with a protein sequence, get 6,250 LULA-3 molecules tested by AS-MS binary (Om sources protein by default, or register ~100 µg BSA-free customer protein upfront or post-order) | `discovery_assays`, `discovery_launch_quote`, `discovery_launch_order`, `discovery_register_customer_protein`, `discovery_launch_get` |
| Discovery (Customer-Selected AS-MS) | Bring your own model and test selected Om Accessible Space molecules by AS-MS binary (`$80`/molecule) or AS-MS absolute quantification (`$500`/molecule on Small/`om_50`, returning `kd_nm` + `binding_curve_nm_to_percent_bound`) | `discovery_assays`, `discovery_checkout_quote`, `discovery_checkout_order`, `discovery_register_customer_protein`, `discovery_get`, `discovery_results` |
| Om-RL | Score your own model against held-out protein rosters across Relative Affinity (`as_ms_binary`), Absolute Affinity (`patent`, `as_ms_absolute_quantification`), Cellular Absolute Activity (`patent_cellular_activity`), and Cellular Absolute Targeted Degradation (`patent_cellular_degradation`) | `om_rl_releases_list`, `om_rl_dataset`, `om_rl_evaluate`, `om_rl_receipts` |
| Order molecules | Ship selected Om Accessible Space hits to your US lab (`from $125`/molecule) with Wallet Credits | `molecule_tier_pricing`, `molecule_quote`, `molecule_fulfillment_shipping_addresses`, `molecule_fulfillment_shipping_address_create`, `molecule_fulfillment_order` |
| ZenCloud | Structure, docking, design and other typed scientific workloads on a cataloged image | `zencloud_status` with `action=describe`; quote and confirm before `zencloud(action=start)` |
| Diligence | Target landscape with citations | `diligence_search`, then gather / deep only if needed |
| Accessible Space | Fetch or export Om molecules without scoring | `molecule_accessible_space`, `molecule_accessible_space_export` |
| Wallet | Credits balance, Pay now and Pay later | `credits_get`, `pricing_get`; `wallet_pay_now_link` or `wallet_pay_later_invoice` after exact approval; `wallet_quote` only if purchasing needs a quote for a PO |

Also live, supporting those products: fine-tune LULA, molecule quoting, artifacts/jobs, vibe video, evidence lookups.

## Default order

After Hello World, unless the user names a later step:

1. Score a protein with LULA against Om Accessible Space.
2. Quote Discovery **or** quote molecule shipment. Wait for confirm.
3. Evaluate a scoring model on Om-RL if they want closed-label Relative Affinity, Absolute Affinity, Cellular Absolute Activity, or Cellular Absolute Targeted Degradation benchmarks (Case 20).
4. Diligence if they want target context.
5. ZenCloud if they want structure, docking, design, or another typed scientific
   session: describe, quote, and confirm before reserving (Cases 7 and 19).
6. If they ask for Adaptyv, A-Alpha Bio, or my genome, say those are not ready.

Protein sequences for scoring and Discovery: methionine-start amino acid
sequence. Follow the selected tool’s current sequence bounds.

---

## Case 0 — Hello World

**You say**

```text
Run om_status. If Om MCP is healthy, show my Wallet Credits
and list the highest-value things I can do next.
```

**Tools:** `om_status`, `credits_get`, `pricing_get`

**Do this:** Call those three. Then highlight the live omtx.ai next steps:
score a protein with LULA, quote Discovery, evaluate a model on Om-RL, order
molecules, Diligence, or describe available ZenCloud images. Do not launch
scoring, orders, or reservations yet. Do not offer Adaptyv, A-Alpha Bio, or
my genome.

---

## Case 1 — Score a protein against Om Accessible Space

Highest-value first look at a new target.

**You say**

```text
Score this protein with LULA-2 against Small Om Accessible Space,
n=1000, and return the top 25 hits. Wait until scoring finishes.
Also map hotspot residues for the top hit with lula2_residue_map.

[paste a methionine-start amino acid sequence]
```

**Tools:** `lula2_score`, `jobs_wait`, `jobs_get_top_scored_molecules`,
`lula2_residue_map`

**Do this**

1. Require a methionine-start sequence. If missing, ask for it.
2. `lula2_score` with `source=om`. Use the named Accessible Space tier.
   Default **Small** if they do not name a tier. Use LULA-1 (`lula1_score`)
   only if they ask for LULA-1.
3. Use the bounded wait loop in Case 14 with the accepted job ID, then
   `jobs_get_top_scored_molecules` after success. For a ranking across multiple scoring jobs,
   use the [batch export guide](references/lula-batch-top-hits/lula-batch-top-hits.md).
4. `lula2_residue_map` on the top hit (protein sequence + that SMILES) if they
   asked, or after returning ranked hits.
5. Nothing is ordered yet.

For a customer's own molecule list, use `source=uploaded_smiles` and the
uploaded `smiles_artifact_id`. Write UTF-8 text with one SMILES per data
line in a `.smi`, `.smiles`, or `.txt` file. If the input is a CSV, export
its SMILES column without the header. Blank lines and full-line comments
beginning with `#` are skipped. Set `n` to the number of data lines. Keep
the caller's IDs in that order and join results by the zero-based
`input_index` and input artifact identity. Ranked output can reorder rows.

**Reply shape:** Ranked hits from the job, reported as ranks rather than score
values — a score only orders molecules within this protein. Hotspot residues if
mapped. Offer quote-to-order or Discovery next.

---

## Case 2 — Score a proteome (one molecule, many proteins)

Inverse of Accessible Space scoring. Selectivity / off-target.

**You say**

```text
I have one SMILES and a FASTA of proteins.
Upload the FASTA, then score this SMILES across that protein panel with LULA-2.
Return the top proteins this molecule is predicted to bind.
```

**Tools:** `artifacts_upload_bytes`, `lula2_proteome_score` (or
`lula1_proteome_score` if they asked for LULA-1), `jobs_wait`

**Do this:** Upload the FASTA, call proteome score with that
`protein_artifact_id` and the SMILES, wait, return top protein hits.

---

## Case 3 — Fetch Om Accessible Space without LULA

Use when they want Om molecules to score with their own model, docking, or
internal ML.

**You say**

```text
Give me 96 om_50 molecules from Om Accessible Space. Do not score them yet.
```

**Tools:** `molecule_accessible_space` for a bounded slice.
`molecule_accessible_space_export` for the complete customer-safe Om 50
Parquet release (manifest + expiring links, no Wallet Credits charge).

**Do this:** Fetch rows or export. Do not order until they select rows and
confirm a fulfillment quote.

---

## Case 4 — Order selected molecules

Move hits onto the bench.

**You say**

```text
Take the top 10 LULA-2 hits from the last score.
Quote Molecule Fulfillment, then wait for my confirm before placing a
Wallet Credits order to ship those molecules.
```

**Tools:** `molecule_tier_pricing`, `molecule_quote`,
`molecule_fulfillment_shipping_addresses`,
`molecule_fulfillment_shipping_address_create`, `molecule_fulfillment_order`,
`molecule_fulfillment_order_status`

**Do this**

1. Quote the selected rows with `molecule_quote` (preserving each row's
   `source_metadata`). Show the Wallet Credits total from the tool.
2. Check saved addresses via `molecule_fulfillment_shipping_addresses`. If
   `count == 0`, ask the customer for their US delivery details (recipient
   name, street address, city, state, postal code, phone) and save it with
   `molecule_fulfillment_shipping_address_create` (never invent an address), or
   direct them to `https://www.omtx.ai` (Account menu -> Shipping Addresses).
   For international delivery, direct them to `support@omtx.ai`.
3. Call `molecule_fulfillment_order` only after they confirm the total **and**
   the exact shipping address.
4. Physical molecules are a separate order from Discovery AS-MS data.

---

## Case 5 — Fine-tune LULA and rescore

Customer assay labels back into ranking.

**You say**

```text
I have a labeled CSV of binders and non-binders as an Om artifact.
Fine-tune LULA-2 on it, then rescore the same protein against Small
Accessible Space with that derived model.
```

**Tools:** `lula2_finetune` (or `lula1_finetune` if asked),
`finetuned_derived_models_list`, `finetuned_derived_models_get`,
`lula2_score` with `derived_model_id`

Use a labeled UTF-8 CSV with columns `target_id,protein_sequence,smiles,label`.
For the default `train_test` mode include `split` with `train` or `test` on
each row. For `train_all` the split column is optional. Use both binder and
nonbinder examples and set `training_pair_count` to the data-row count.
Read the selected fine-tune endpoint's rate and minimum from `pricing_get`,
calculate the Wallet Credits for that count, and show the total for approval
before calling the fine-tune tool. Launching can reserve credits immediately.
After approval submit `csv_artifact_id`, wait for the derived checkpoint to
be ready, and rescore with its `derived_model_id`.

---

## Case 6 — Submit a Discovery program

For the Om-selected program, look up the fixed Om Discovery Launch package
in `discovery_assays` (`$6,250`, 6,250 LULA-3 molecules, AS-MS binary). When
the package is orderable, call `discovery_launch_quote` with the customer's
exact construct sequence. Show the package scope, Wallet Credits total and
expiry. After the customer approves, call `discovery_launch_order` with the
same sequence, returned `quote_fingerprint` and `expires_at`. Keep the same
operation key for retries. By default (`customer_supplied_protein=False`), Om
automatically sources a matched protein preparation for your sequence and
displays the sourced construct on your order (`discovery_get` /
`discovery_results`) — ordinary customers only need to provide
`protein_sequence`. If the customer wants to ship ~100 µg of their own
BSA-free protein instead, they must provide all customer-material details
(`protein_sequence`, `molecular_weight_kda`, `concentration_mg_ml` or
`concentration_um`, and complete BSA-free `buffer_composition`) either upfront
with `customer_supplied_protein=True` on `discovery_launch_quote` and
`discovery_launch_order`, or afterward tied to their booked order via
`discovery_register_customer_protein(order_id=..., ...)` — both return
`protein_shipment` with their minted blind `OM-<id>` vial label and overnight
dry-ice receiving address (never put target names on tubes). For Om Discovery Launch, `discovery_results` returns
only identified binders (non-binder library SMILES stay private while aggregate
screened/binder/non-binder counts appear in `results_summary`). Use the returned
order ID with `discovery_get` (or `discovery_launch_get`) to follow protein
intake and assay progress; Om also emails the customer when results publish. If
this environment has no orderable fixed package, direct the customer to
[Om Discovery Launch](https://omtx.ai/contact).

For AS-MS on a customer's own selection (`$80`/molecule), use the checkout tools below.

**You say**

```text
Quote AS-MS for the exact SMILES I selected and the protein sequence I supplied.
Show the Wallet Credits total so I can review it before ordering.
```

**Tools:** `discovery_checkout_quote`, `discovery_checkout_order`,
`discovery_register_customer_protein`, `discovery_get`, `discovery_results`, `credits_get`

1. Use `candidate_source="customer_selected"` with the selected SMILES, the
   matching count, the accessible space, the protein sequence and assay
   (`as_ms_binary` for single-concentration bind/no-bind at `$80`/molecule on Small,
   or `as_ms_absolute_quantification` for concentration-series apparent `kd_nm`
   and `binding_curve_nm_to_percent_bound` at `$500`/molecule on Small; `as_ms_relative_quant`
   remains coming soon). A customer may select molecules from their own LULA scoring results.
2. Quote the exact inputs. Show the returned selection, destination, material
   terms, price components and `total_credits`. Preserve `quote_fingerprint`;
   do not reuse remembered prices or substitute a different selection.
3. After the user confirms those terms and total, call
   `discovery_checkout_order` with the same inputs and fingerprint. Keep one
   stable `idempotency_key` for this logical order, including retries after a
   lost response. If the quote is stale or the inputs change, quote again and
   obtain confirmation of the revised terms before ordering.
4. Use `discovery_get` with the accepted order ID for status. A timeout is an
   unknown outcome; recover the original order before creating another.

Read released assay data with `discovery_results` using the order ID (for
customer-selected AS-MS orders, `discovery_results` always returns every
molecule you selected, both binders and non-binders; Om also emails the customer
when results publish). By default (`customer_supplied_protein=False`), Om automatically sources a
matched protein preparation for your sequence and shows the sourced construct on
your order (`discovery_get`). To ship ~100 µg of customer-supplied BSA-free
protein instead, set `customer_supplied_protein=True` with
`molecular_weight_kda`, `concentration_mg_ml` (or `concentration_um`), and
complete BSA-free `buffer_composition` on `discovery_checkout_quote` and
`discovery_checkout_order` (or register afterward against your `order_id` with
`discovery_register_customer_protein`) to receive your blind `OM-<id>` vial
label and overnight dry-ice shipping address in `protein_shipment`. For physical delivery of selected molecules, use
Molecule Fulfillment (Case 4).


---

## Case 7 — Structure, docking, or design with ZenCloud

Hub is retired for new work. Use ZenCloud for new model execution, including
when an older client still advertises Hub launch tools. Do not submit new
`hub_*` work or retry an old Hub job to create a replacement attempt.

**You say**

```text
Describe the available ZenCloud images for this protein-ligand pair.
If Boltz-2 is available, inspect its input schema and quote a reservation.
Wait for my confirmation of the full Wallet Credits total and term before
reserving, then run the prediction and inspect the returned results.
```

**Tools:** `zencloud_status`, `zencloud`, and `artifacts_upload_bytes` when
the selected image requires files. Follow the complete workflow in Case 19.

**Do this:** Describe the catalog, then the selected image. Obtain its current
applications, parameters and file contract; do not reuse a Hub request body.
For former Hub BindCraft work, inspect the ZenCloud `bindcraft2` image and its
linked guidance. A former Hub model name does not prove a ZenCloud image is
available. If it is absent, report that limitation without falling back to Hub.

For an existing Hub job, retain its job ID and use the historical status,
export and authorized artifact readers in Case 14. Preserve the original
scientific results and their limitations; retirement does not require rerunning
them. Use exact known public artifact names. A missing artifact list alone does
not prove that an authorized named download is unavailable, and a preview does
not establish delivery of the full native result.

---

## Case 8 — Diligence / learn more about a target

**You say**

```text
Use Om MCP to search KRAS and summarize the therapeutic strategy,
current clinical context, and the highest-signal citations.
```

**Deep follow-up**

```text
Run deep diligence on KEAP1 resistance mechanisms and give me the
strongest evidence with citations.
```

**Tools:** `diligence_search`, then `diligence_gather` or
`diligence_deep_diligence` only if the first result warrants it.
Also `diligence_crawl`, `diligence_synthesize_report`,
`diligence_get_target_diligence_report`, `diligence_gene_keys_list`,
`jobs_get_deep_diligence_result`, `jobs_get_synthesize_report_result`.

**Do this:** Search first. Stay inside retrieved evidence. If a claim is not
in the sources, say so. Do not invent citations.

---

## Not ready — do not run these

If the user asks for Adaptyv, A-Alpha Bio, or my genome:

- Say that product is not ready yet / coming soon.
- Do not call `adaptyv_*`, `aalphabio_*`, or `my_genome_*`.
- Offer a live omtx.ai path: LULA, Discovery, Om-RL, Diligence, ZenCloud, or
  molecule orders.

---

## Case 12 — Quote selected Om Accessible Space molecules

**You say**

```text
Quote these Om Accessible Space molecules for shipment to my US lab.
Do not place an order until I confirm.
```

**Tools:** `molecule_accessible_space`, `molecule_quote`, then fulfillment
tools from Case 4 if they want to ship.

**Do this:** Fetch or verify the rows from Om Accessible Space and quote them.
Place a fulfillment order only after they confirm the Wallet Credits total and
shipping address.

---

## Case 14 — Artifacts, jobs, and retries

**You say**

```text
Upload this file to Om artifacts and then use it as the input to the next
ZenCloud workflow, following the selected image’s file-input contract.
```

```text
Export this completed Om job as JSON and summarize the most important
fields for a scientist reviewing the run.
```

**Tools:** `artifacts_upload_bytes`, `artifacts_create_upload_url`,
`artifacts_finalize_upload`, `artifacts_get`, `jobs_history`,
`jobs_status`, `jobs_wait`, `jobs_export_json`, `jobs_get_artifact_url`,
`jobs_download_artifact`, `retry_job`

For every asynchronous job in this playbook, retain the accepted `job_id` and
call `jobs_wait(job_id=..., timeout_s=25)`. If it returns `wait_timeout` /
`wait_status="timed_out"`, the job is still running or its latest state is not
yet known: repeat the bounded wait with the **same** ID. A wait timeout does
not cancel a job and is not a reason to submit or retry the workload. Use
`jobs_status` if a client cannot complete a wait call; respect any returned
polling interval. Continue until the job reaches a terminal state or the
user's agreed observation deadline, then retrieve results only after success.
Report failed or cancelled work from its actual status. At an observation
deadline, report the latest state and retained ID so monitoring can resume.
Do not request one multi-minute or multi-hour MCP wait.

For the global top rows across a completed LULA batch, use `lula_batch_top_hits`
once with the batch ID and requested `top_n`. A completed export costs 500 Wallet
Credits ($5). After approval, submit the export, wait on its returned job ID
with `jobs_wait`, then use `jobs_get_artifact_url` for `batch_top_hits/ranked.csv`.
An existing export can be reopened for free. See the [batch export guide](references/lula-batch-top-hits/lula-batch-top-hits.md)
for batch lookup, limits, and result counts.

---

## Case 15 — Vibe / discovery video

**You say**

```text
Use Om MCP to submit a discovery video request for KRAS. Use this music
prompt: "high-energy 90s hip hop focus track for target discovery." Use a
visual prompt with molecular structures, target context, and Om's dark
discovery aesthetic. Set the title hint to "KRAS Discovery Session."
```

```text
List my Om MCP vibe video submissions and show me the newest request
status, title hint, and moderation state.
```

**Tools:** `vibe_video_submit`, `vibe_video_list`, `vibe_video_status`

**Do this:** Include music prompt, visual prompt, and title hint on submit.
This creates a reviewed media request, not a guaranteed instant video.

---

## Case 16 — Add Wallet Credits

**You say**

```text
Check my Wallet Credits. If I need more, show me Pay now and Pay later,
and ask me before creating a link or invoice.
```

```text
My purchasing office needs a quote for $1,000 of Wallet Credits before
they can issue a PO. Make the quote, then ask me before creating the invoice.
```

**Tools:** `credits_get`, `pricing_get`, `wallet_quote`, `wallet_pay_now_link`,
`wallet_pay_later_invoice`, `users_profile`

**Do this:**

- Show the live balance. Amounts are US dollars, and 1 Wallet Credit = $0.01.
  New Wallet funding and procurement quotes start at $10.00 (1,000 credits).
  Never guess an amount or round it up. For a smaller request, explain the
  minimum and ask how much to add. Keep the original amount on retries.
- Pay now is a checkout link the user pays in their own browser. It has a
  per-payment card limit; above it, use Pay later. Do not suggest forwarding
  the link. If someone else will pay, use Pay later.
- Pay later is a bank-transfer invoice with an optional PO. Ask for the
  purchaser's institution, billing email and address.
  Never invent them or use the signed-in user instead. Credits still go to the
  signed-in Om account. Om emails the invoice to the account's own address, so
  give the user the returned invoice link for their accounts payable team.
- Make a quote only if purchasing needs one before a PO. `wallet_quote` creates
  no invoice or payment and returns a PDF file: save it for the user and never
  paste it into chat. If it cannot be saved here, the user can download it on
  omtx.ai: Billing & Plans, Add Wallet Credits, then Pay later. Use the same
  purchaser on the invoice later.
- Make one invoice per purchase. Before creating it, ask whether an invoice was
  already made on omtx.ai or the PO was emailed to finance@omtx.ai. If so, do
  not create another. A PO that arrives after the invoice goes to
  finance@omtx.ai.
- Show the amount (and for Pay later the purchaser and PO), then wait for the
  user's exact sentence. A general yes is not enough, and a changed amount
  needs a new sentence. Examples:
  `I approve creating a $500.00 Wallet Credits checkout link.`
  `I approve creating a $6,250.00 Wallet Credits invoice.`
- Give each request its own `idempotency_key`, and reuse it only to retry that
  same unchanged request. The invoice after a quote is a new request.
- Credits appear only after payment clears; bank transfers can take days.
  Check with `credits_get`. `wallet_topup_status` only reads older saved-card
  top-ups, not Pay now links or Pay later invoices.

---

## Case 17 — Target evidence lookups

Use when Diligence is too heavy or they want a named public source. Prefer
`diligence_search` first for a landscape brief.

Then, as needed, public-source tools such as: `query_uniprot`,
`query_pubmed`, `query_chembl`, `query_pdb`, `query_clinicaltrials`,
`query_opentargets`, `query_ensembl`, `query_ncbi_gene`, `build_target_brief`,
`build_compound_evidence_brief`, `build_structure_brief`, and the matching
`get_*` detail tools.

Stay inside retrieved evidence. If it is not in the source payload, say so.

---

## Case 18 — End-to-end session

Typical customer loop in one chat:

1. Hello World.
2. Diligence on the target if they want context.
3. Score the protein (Case 1).
4. Optional residue map and a quoted ZenCloud prediction on the top hit
   (Cases 1, 7 and 19).
5. Quote Discovery **or** quote molecule shipment (Cases 6 or 4), or evaluate a
   scoring model on Om-RL (Case 20).
6. Wait for confirm. Then order or evaluate.

Keep outputs in context. Do not restart from scratch unless the user changes
the target.

---

## Case 19 — ZenCloud scientific sessions

**You say**

```text
Describe available ZenCloud images. If STORMM supports RDKit preparation,
quote the shortest permitted reservation to prepare ethanol (SMILES CCO).
Show the complete Wallet Credits price and fixed-term policy. Wait for my
confirmation before reserving, then run it and validate the returned files.
```

**Tools:** `zencloud_status` for `describe` and `get`; `zencloud` for `start`
and `run`.
Use `artifacts_upload_bytes` for required file inputs and `credits_get` for
the current balance. There is no separate quote, stop, or extend action.

Before quoting a BindCraft2 design, or handling its controls, memory failures,
results or continuation, read
[references/zencloud-bindcraft2.md](references/zencloud-bindcraft2.md).
It covers total target-plus-binder size, bounded OOM recovery and reviewed
cropping, and distinguishes functional tests from binder discovery. Observed
execution sizes are not guaranteed capacity limits or proof of accepted designs.

For BoltzGen on rented compute, read
[references/boltzgen/zencloud-boltzgen.md](references/boltzgen/zencloud-boltzgen.md).
It includes three vetted starting examples, complete run templates and input
manifests while preserving customer control over scientific settings.

**Do this**

1. **Describe first.** Read the active image's applications, parameter schema,
   file types and size limits, reservation bounds, hourly Wallet Credits rate,
   and artifact retention policy. Use only an advertised application and its
   typed inputs. Do not infer support from the image name or copy a remembered
   application list, price, or reservation limit.
   Use `zencloud_status(action="describe")` for catalog discovery, then
   `zencloud_status(action="describe", image=...)` for the selected image’s
   complete schemas and run guidance before preparing work. The catalog
   summary omits parameter schemas. An absent or inaccessible image is not
   an available paid path.
2. **Choose a session.** Reuse a known owned, ready session when the user wants
   to continue there. If the response lists open sessions, or the user wants
   several workloads, resolve whether to share a session sequentially or open
   additional sessions for parallel work. Each additional session needs its
   own full-term quote and confirmation. A missing session list does not prove
   no session exists.
3. **Quote before start.** For a new session, validate the chosen image and
   `reservation_minutes` against the live minimum, maximum, and increment.
   Calculate the full-term total as
   `ceil(wallet_credits_per_hour * reservation_minutes / 60)` using the live
   catalog rate. Show the image, term, exact total, available Wallet Credits,
   and fixed-term policy. Wait for confirmation of those values before
   `action=start`. If the catalog or quote changes, confirm the revised values.
4. **Wait for readiness.** Start with the approved image and term, recording
   the accepted `session_id`. Poll `action=get` with that ID until `ready` or
   a terminal state. The paid clock starts at readiness; use the returned
   `term_started_at` and `expires_at`. The complete term is charged once at
   readiness. After readiness it cannot be cancelled, extended, or refunded;
   workload failure or early completion does not reduce that charge. A failed
   provisioning attempt follows the returned status and Wallet outcome; do not
   invent a confirmed refund from an error alone.
5. **Run typed work sequentially.** Use `action=run` with the accepted session
   ID, schema-valid `parameters`, and any required `files` mapping. Upload file
   inputs as owned Om artifacts first; use their accepted artifact IDs, the
   contract's file paths, and allowed media types. Do not send shell commands
   or arbitrary executables. Record the accepted `invocation_id`, then poll
   `action=get` with both IDs through its terminal state. Only one invocation
   runs per session; `session_busy` is not a queue. Wait for the current work
   before submitting the next invocation on that session.
   Read `run_input_schema` for the full envelope and `parameter_schema` for
   image parameters. Each named file slot binds a registered artifact UUID to
   a `files/` path. A chat/workspace upload ID is not that UUID; bytes and
   SHA-256 are server-resolved. Examples must retain `action`, `session_id`,
   `parameters`, and `files`, with explicit placeholders for unknown IDs.
6. **Validate results.** For `completed`, retrieve the authorized output
   artifact while retention permits. Check archive bytes and SHA-256 against
   the response, then file sizes and hashes against the output manifest.
   Inspect the scientific results and report their limitations. `failed` and
   `cancelled_at_expiry` do not provide a successful output archive. At fixed
   expiry, active work is cancelled; completed exports follow the returned
   retention deadline. Get a fresh authorized download URL when an old link
   expires, while the artifact is still retained.

Keep stable `idempotency_key` values for the original start and run requests.
After a timeout or uncertain write, preserve the original key and accepted IDs;
recover the original operation through supported status or same-key replay.
Do not blindly start a replacement reservation or repeat a workload. If no
accepted ID is available and the client cannot recover the original operation,
report the uncertainty and seek support before another paid attempt.

**Reply shape:** The actual session and invocation states, quoted and confirmed
charge outcome, validated authorized results, retention deadline, and any
scientific limitations. Do not infer successful science from an accepted run.

---

## Case 20 — Evaluate a model on Om-RL

Closed-label benchmarks across four live tracks — **Relative Affinity**
(`as_ms_binary`), **Absolute Affinity** (`patent` biochemical Kd/Ki/IC50 and
`as_ms_absolute_quantification`), **Cellular Absolute Activity**
(`patent_cellular_activity` target cellular pIC50/pEC50), and **Cellular
Absolute Targeted Degradation** (`patent_cellular_degradation` pDC50) — without
exposing ground-truth labels.

**You say**

```text
Search open Om-RL protein releases (or page through them), showing molecule
counts, assay types, plan requirements, and Wallet Credits prices. Download the
unlabeled roster for the target I pick, upload my predictions, show me the exact
Wallet Credits charge for approval, and return the full scorecard once I confirm.
```

**Tools:** `om_rl_releases_list`, `om_rl_dataset`,
`artifacts_create_upload_url`, `artifacts_finalize_upload`, `om_rl_evaluate`,
`om_rl_receipts`, `credits_get`

**Do this**

1. **Search or page releases first.** Call `om_rl_releases_list` using
   `assay_type`, `protein` (matches the gene plus its clinical point mutants,
   e.g. `"KRAS"` returns WT `KRAS` and `KRAS G12D/G12V/G12C`), or `search`
   (case-insensitive substring across protein, `target_slug`, and
   construct/UniProt accession), or page the full 400+ catalog with `limit=50`
   and `offset` (following `next_offset` until `null`). Read the live
   `environment_id`, `release_id`, `molecule_count`, `min_plan_key`, and
   `price_credits` (1 Wallet Credit = $0.01). Never invent target availability
   or prices.
2. **Download the unlabeled roster.** Call `om_rl_dataset` with
   `environment_id` (or an earlier `release_id`, and optional `since_revision`
   for incremental changes). It returns `protein_sequence`, `dataset_revision`,
   `total_molecules`, and `{pair_id, smiles}` rows with no labels. On MCP
   clients that truncate large tool outputs, pass `molecule_limit=200` and
   follow `next_molecule_offset` until `null` to assemble all `total_molecules`
   rows before scoring.
3. **Upload scores for full rosters.** Produce one finite numeric score per
   downloaded `pair_id` across all `total_molecules` (higher score means
   stronger predicted binding). For full rosters (hundreds to thousands of
   molecules), save a JSON object mapping every `pair_id` to its score (or a
   two-column `pair_id,score` CSV), upload it via
   `artifacts_create_upload_url` -> HTTP PUT -> `artifacts_finalize_upload`,
   and pass `scores_artifact_id`. Small rankings may pass `scores` inline.
4. **Confirm the price before charging.** Show the release, molecule count,
   and exact `price_credits` alongside `credits_get`. Wait for explicit user
   confirmation of that total before calling `om_rl_evaluate` with
   `accepted_price_credits`. When benchmarking across many targets, respect any
   `retry_after_seconds` rate-limit backoff returned by the Gateway.
5. **Recover safely and browse history.** Retrying `om_rl_evaluate` with the
   exact same release and ranking (inline or via artifact) recovers the original
   receipt without a second charge. Use `om_rl_receipts` to fetch a specific
   `receipt_id`, filter by `environment_id` or `target_slug`, or page past 20
   scorecards with `limit` (up to `100`) and `offset` (`next_offset`).

**How Om-RL scores Relative Affinity (`as-ms-binary-classifier/v2`)**

- Rank each molecule once (higher score means more likely binder). Its weight is
  the sum of its positive AS-MS observations across screens (for example, calls
  of 1, 0, and 1 give a weight of 2; 4 hits in 4 screens counts 4; misses add
  nothing).
- **EF1%** divides the mean weight in the top `ceil(N / 100)` ranked molecules
  by the mean weight across all evaluated molecules. Report the saved value as
  **EF1%** for both new and historical receipts.
- **ROC-AUC** credits every pair where the molecule with more positive
  observations ranks higher, weighted by the difference in positive
  observations (matching ordinary ROC-AUC when every molecule is 0 or 1).
- **Average precision** weights each molecule by its positive observations and
  divides by the best achievable ordering of those weights, so a perfect
  ranking scores 1.0.
- Ground-truth labels stay server-side; the response returns aggregate metrics
  and uncertainties only.

**How Om-RL scores Absolute Affinity, Cellular Absolute Activity, and Cellular Absolute Targeted Degradation (`affinity-regression/v1`)**

- Check `evaluator_version` / `task_type` on `om_rl_releases_list`. When
  `evaluator_version` is `affinity-regression/v1` (`task_type="affinity_regression"`,
  covering `patent` biochemical affinity, `patent_cellular_activity` cellular pIC50/pEC50,
  `patent_cellular_degradation` cellular pDC50, and `as_ms_absolute_quantification`),
  submit one predicted **`pActivity = 9 - log10(nM)`** per downloaded `pair_id`
  (for example `6.0` = `1 µM`, `9.0` = `1 nM`; higher means stronger binding).
- Scoring uses **exact-first median + one-sided censored bounds** without
  dropping censored observations: molecules with exact `=` measurements use
  their median `pActivity` (two-sided error); ceiling-only (`<`/`<=`) and
  floor-only (`>`/`>=`) molecules incur zero error on the satisfied side of the
  bound.
- Scorecards return full-roster `c_index`, `censored_rmse`, `censored_mae`,
  `within_0_5_log`, `within_1_0_log`, and exact-subset `spearman`,
  `kendall_tau`, `pearson`, `rmse`, `mae`, `r2` (each with bootstrap `ci95`,
  `null_median`, and permutation `perm_p`).

---

## If a tool does not appear

- Restart the client after adding the server.
- Finish OAuth in the client. Om asks for email only. If openid/profile/phone
  appears, cancel instead of approving.
- Confirm the URL is exactly `https://agents.omtx.ai/mcp`.
- Use the same email on Om that they authorized in the browser.
- If the Wallet payment tools (`wallet_quote`, `wallet_pay_now_link`,
  `wallet_pay_later_invoice`) are still missing after one reconnect, the user
  can add credits on omtx.ai: Billing & Plans in the account menu, then Add
  Wallet Credits.

## Support and contact

- **General, order, scientific, shipping, or technical issues:** email
  `support@omtx.ai` with your `order_number`, `job_id`, `session_id`, or
  `request_id`.
- **Billing, quotes, POs, and invoices:** email `finance@omtx.ai`.
- **Account settings, Legal Terms, Shipping Addresses, and Connected Apps:**
  `https://www.omtx.ai` (Account menu).
