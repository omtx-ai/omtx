# LULA-2 Construct Selection And Rank Counter-Screening

Use this workflow when ranking small molecules with `lula2_score` on multi-domain
or disordered proteins, or when filtering promiscuous hits before candidate
selection, docking, or experimental validation. Each additional construct or
control run is a separate paid scoring job — confirm the total Wallet Credits
before launching multiple runs.

## 1. Score the binding domain on multi-domain or disordered proteins

Full-length multi-domain receptors, multi-domain enzymes, and proteins with long
intrinsically disordered tails can dilute cross-attention across non-pocket
regions. When the target has an annotated catalytic or ligand-binding domain:

1. Resolve the canonical sequence with `query_uniprot` (verify organism and
   reviewed entry).
2. Inspect domain, active-site, and binding-site boundaries with
   `get_interpro_protein_domains(uniprot_id=...)`.
3. Extract the exact 1-based inclusive domain construct with
   `derive_protein_sequence_segment(sequence=..., start_residue=..., end_residue=..., label=...)`.
4. Score that domain sequence with `lula2_score`. Derived domain segments do not
   need an N-terminal methionine for `lula2_score` or `lula2_residue_map`
   (physical Discovery expression constructs still require a methionine-start
   sequence).

**When to keep full-length in the comparison:** If the binding pocket is
uncharacterized, allosteric, or potentially spans a disordered or multi-domain
interface, score **both** the full-length sequence and the candidate domain
construct rather than blindly truncating. Record exact residue boundaries and
compare candidate sets explicitly.

## 2. Counter-screen by within-protein rank to remove sticky molecules

Single-protein rankings can still elevate promiscuous molecules that score
highly across unrelated proteins. To separate target-specific candidates from
background binders:

1. Choose **2–3 sequence-dissimilar, unrelated soluble control proteins**
   (avoiding close homologs or paralogs of the target).
2. Score the target and each control protein with `lula2_score` on the **exact
   same molecule population**:
   - For `source="om"`, pass identical `tier`, `n`, and `seed` (and join full
     published score shards by `om_compound_id`).
   - For `source="uploaded_smiles"`, reuse the same `smiles_artifact_id` and
     `n` (and join by zero-based `input_index`).
3. Convert each protein's scores independently into **within-protein rank
   percentiles** (`rank / N`, where rank `1` is the highest score within that
   protein). Never subtract or compare raw score values across separate protein
   runs.
4. **Filter sticky hits:** Exclude molecules that rank in the top **10–20%**
   (`rank / N < 0.20`, or tighter `0.10` for stricter triage) of any
   sequence-dissimilar control protein, then rank the remaining candidates by
   their target rank percentile.
5. **Handle paralogs separately:** Leave close family members and structural
   neighbors unpenalized during general hit finding; annotate their
   within-protein rank percentiles for review, and apply a paralog filter only
   when subtype selectivity is an explicit program goal.

## 3. Keep follow-up attribution and triage distinct

- `lula2_residue_map` returns ligand-conditioned raw cross-attention for a
  single protein-ligand pair. Use it as a follow-up hypothesis check on
  prioritized hits, not as a calibrated pocket predictor, contact probability,
  or validated binding site.
- After rank counter-screening, apply chemical diversity, physicochemical
  property checks, and stereochemistry preservation before quoting physical
  fulfillment (`molecule_fulfillment_order`) or wet-lab validation
  (`discovery_checkout_quote`).
