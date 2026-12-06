---
name: flag-mfw-axioms
enabled: true
event: file
action: block
conditions:
  - field: file_path
    operator: regex_match
    pattern: procint/ProcInt/MFW/.*\.lean$
  - field: new_text
    operator: regex_match
    pattern: ^\s*(sorry|admit|axiom|opaque)\b(?!.*:=)
---

🛑 **Axiom/Opaque/Sorry/Admit detected in MFW module**

You are adding an axiom, opaque, sorry, or admit statement to a file under `procint/ProcInt/MFW/`.

**What this means:**
- `axiom` - Unproven assumption
- `opaque` - Hidden implementation (potential soundness risk)
- `sorry` - Incomplete proof
- `admit` - Admitted without proof

**Next steps:**

1. Check `procint/ProcInt/MFW/AUDIT_FOLLOWUP.md` to see if this is documented as known
2. If it IS documented there, add a comment in your code linking to that doc
3. If it is NOT documented, please add an entry to AUDIT_FOLLOWUP.md explaining:
   - Why this axiom/opaque is necessary
   - What it assumes or hides
   - Any plans to formalize it in the future

**Examples of good citations:**
```lean
-- See procint/ProcInt/MFW/AUDIT_FOLLOWUP.md: "Temporary axiom for streaming"
axiom stream_soundness : ...
```

This is a blocking rule to ensure all unsound constructs are tracked and justified.
