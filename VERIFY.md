# Verification

## Build

Run both blocks in order in the same POSIX shell at the root of a fresh checkout. The five files are this guide, the citation, the licence, the README and the TeX source. The first block checks the inventory and the SHA-256 digests of the licence and the TeX source, then creates `pdftex/` and `xetex/`. The README and the citation file are not digested: they received the paper's DOI after the archive was made.

We used pdfTeX 3.141592653-2.6-1.40.29 (TeX Live 2026), Tectonic 0.17.0 with its bundle cached, Poppler (`pdfinfo` and `pdftotext`) and Python 3. For a first online Tectonic build omit `--only-cached`. The fixed build timestamp is 28 November 2026 UTC.

```sh
set -eu
export SOURCE_DATE_EPOCH=1795824000
python3 -E - <<'PY'
from pathlib import Path
from hashlib import sha256
expected = {
    "LICENSE": "c71d239df91726fc519c6eb72d318ec65820627232b2f796219e87dcf35d0ab4",
    "paper.tex": "85d5badb17d611b5168d7deac8fefdae8ae30de23ecc323c5c14da7e504dc3da",
}
names = {p.name for p in Path(".").iterdir() if p.name != ".git"}
if names != set(expected) | {"VERIFY.md", "README.md", "CITATION.cff"}:
    raise SystemExit(f"Unexpected inventory: {sorted(names)}")
for name, digest in sorted(expected.items()):
    if sha256(Path(name).read_bytes()).hexdigest() != digest:
        raise SystemExit(f"Digest mismatch: {name}")
    print(name, "OK")
PY
mkdir pdftex xetex
cp paper.tex pdftex/
cp paper.tex xetex/
(cd pdftex && for pass in 1 2 3; do
  pdflatex -interaction=nonstopmode -halt-on-error paper.tex > "pass$pass"
done)
(cd xetex && tectonic -X compile --only-cached --keep-logs paper.tex > build.log 2>&1)
for d in pdftex xetex; do
  if grep -Ei 'undefined|multiply defined|Overfull|Missing character|Rerun to get' "$d/paper.log"; then
    exit 1
  else
    status=$?
    [ "$status" -eq 1 ] || exit "$status"
  fi
  info=$(LC_ALL=C pdfinfo "$d/paper.pdf")
  pages=$(printf '%s\n' "$info" | awk '/^Pages:/ {print $2}')
  printf '%s %s pages\n' "$d" "$pages"
  [ "$pages" = 97 ] || exit 1
done
```

Expected output

```text
LICENSE OK
paper.tex OK
pdftex 97 pages
xetex 97 pages
```

The reference pdfLaTeX PDF has SHA-256 `4bb0d09bfc8e2b0ee24b557051197fb29799ba3979e1c7736a60ce5ab721eac6`. This digest is specific to the build environment. The blocks compare the printed content listed below across engines.

## Computation

The proof requires no numerical computation or exhaustive search. There are no calculation files or numerical outputs.

## Reproduction

These checks compare the theorem headings and numbered displays in both PDFs with the expected sequences and check that the source is ASCII. They do not verify the mathematics.

```sh
for d in pdftex xetex; do
  pdftotext -layout "$d/paper.pdf" "$d/text"
done
python3 -E - <<'PY'
import re
from pathlib import Path
Path("paper.tex").read_text(encoding="ascii")
counts = (5, 3, 2, 2, 3, 2, 1, 5, 3)
expected = [f"{s}.{j}" for s, n in enumerate(counts, 2)
            for j in range(1, n + 1)]
for d in ("pdftex", "xetex"):
    s = Path(d, "text").read_text(encoding="utf-8")
    if re.findall(r"^Theorem ([ABC])\.", s, re.M) != list("ABC"):
        raise SystemExit(f"{d}: unexpected theorem headings")
    tags = re.findall(r" {2,}\((\d+\.\d+)\) *$", s, re.M)
    if tags != expected:
        raise SystemExit(f"{d}: unexpected equation tags {tags!r}")
print("ASCII source, Theorems A, B and C, 26 expected equation tags")
PY
```

Expected output

```text
ASCII source, Theorems A, B and C, 26 expected equation tags
```
