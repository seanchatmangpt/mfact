---
name: warn-mathlib-edits
enabled: true
event: file
action: warn
conditions:
  - field: file_path
    operator: regex_match
    pattern: (Mathlib|MathlibTest|Archive|Counterexamples|batteries)/.*\.lean$
---

⚠️ **Mathlib library file edit detected**

You are editing a file in the Mathlib ecosystem:
- `Mathlib/` - Core Mathlib library
- `MathlibTest/` - Mathlib test suite
- `Archive/` - Historical or deprecated Mathlib content
- `Counterexamples/` - Counterexample collection
- `batteries/` - Batteries (Std library extensions)

**Is this intentional?**

Before proceeding, confirm:
- [ ] This is an intentional patch to Mathlib or its ecosystem
- [ ] You have documented the reason for this patch
- [ ] This change aligns with the project's Mathlib patching policy
- [ ] You have considered submitting upstream instead

**Common reasons for Mathlib edits:**
1. **Porting to newer Lean/Mathlib:** Migration of verified code
2. **Temporary workaround:** Pending upstream fix (should have an issue number)
3. **Extended functionality:** Adding lemmas needed for this project
4. **Bug fix:** Fixing a soundness issue (coordinate with Mathlib team)

**Note:** This is a warning only. You may proceed, but ensure the edit is deliberate and documented.
