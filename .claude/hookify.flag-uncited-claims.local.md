---
name: flag-uncited-standing-claims
enabled: true
event: file
action: warn
conditions:
  - field: new_text
    operator: regex_match
    pattern: \b(ALIVE|proven|verified|PROVEN)\b
  - field: new_text
    operator: not_contains
    pattern: theorem|lemma|verifier receipt|AUDIT|citation|proof|See|ref:|Reference
---

⚠️ **Standing claim detected without obvious citation**

You've added a line containing a standing status claim: `ALIVE`, `proven`, `verified`, or `PROVEN`.

**What this rule checks:**
This rule flags standing claims (assertions that something is formally verified or alive) when they don't appear alongside a citation or reference to supporting evidence.

**Best practices:**
1. **Link to a theorem or proof:** "ALIVE (proven in theorem_foo in Mathlib)"
2. **Reference verification receipt:** "ALIVE (verified by verifier_xyz on date)"
3. **Cite existing documentation:** "proven (see AUDIT_FOLLOWUP.md, line 42)"
4. **Explain the standing:** "ALIVE: This construct is sound because..."

**Examples of good citations:**
```
-- Status: ALIVE (proven in theorem_stream_preservation, Mathlib.Data.Stream)
def stream_fold : Stream α → (α → β → β) → β → β := ...

-- ALIVE: verified by receipt procint/receipts/mfw-core-v1.json
axiom my_axiom : Prop := ...

-- Standing claim verified in procint/ProcInt/MFW/AUDIT_FOLLOWUP.md (section "Soundness of XYZ")
```

**Note:** This is a warning only. If this is existing documented standing (already referenced elsewhere), you can proceed. But please ensure the claim is actually justified by evidence.
