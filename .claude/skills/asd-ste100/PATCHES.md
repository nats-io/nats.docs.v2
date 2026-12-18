# Local patches

This folder is upstream's at the commit `metadata.source` names in
`SKILL.md`. These edits are local. Carry them forward when you copy a
newer upstream commit over the folder, and drop each one that upstream
has fixed.

- `SKILL.md` frontmatter: the description is folded and ends with its
  requirements, and `metadata.source` names the commit.
- `scripts/ste-lint.py`, `_mask_markup`: blanks text a reader never sees
  before the checks run. That is the inside of HTML comments, attribute
  values in HTML and JSX tags, and MDX `import` and `export` statements.
  Lines and columns stay the same. Without it, `import Tabs from
  '@theme/Tabs';` is a semicolon finding and an attribute such as
  `data-type="backup-validate"` counts toward synonym rotation.
- `scripts/ste-lint.py`, the fence parent: keeps the list stack an
  `_ItemStack` (`list_stack.copy()`). A list that continues after a quoted
  fence otherwise fails with `TypeError: list.append() takes exactly one
  argument`.

`--selftest` covers all three.
