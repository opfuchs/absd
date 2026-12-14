# Fork charter

The fork owner's decisions as of 2026-12-14. The charter is in force once
the owner has merged it to `main`.

## What this tree is

This repository is an independent fork of ABSD. Its base is the public
ABSD Developer Preview 4 source release, commit `707914f` of
`https://github.com/unpingable/absd` (2026-12-09).

It is not an ABSD release and has no release identity of its own:

- No binary kit, checksum file or release receipt of ABSD describes this
  tree.
- `SOURCE-MANIFEST.toml` describes the base. Its `kernel` entry no longer
  matches `kernel/` here; see [Known gaps](#known-gaps).
- Statements in the inherited documents about what Developer Preview 4
  supports, or what was qualified, are statements about the base.

The fork owner is `opfuchs`. The upstream project and its owner have not
reviewed, accepted or endorsed anything added here.

## Relationship with upstream

The fork is a closed, in-house project, developed on its own. It takes no
outside contributions. `main` is the fork's trunk and is ahead of upstream
by design.

- Upstream is fetched for reference. Nothing here is shaped as a proposal
  to it, and upstream's contribution rules do not govern this tree.
- If the two are ever reconciled, that happens by discussion between the
  owners, not by keeping the histories mergeable.
- Upstream changes are taken deliberately, one decision at a time. There
  is no standing promise to follow upstream releases.
- One copy of the repository is publicly readable. Whether it stays public
  is undecided; while it does, it carries this charter.

## Priorities

When these conflict, the earlier one wins.

1. **Security properties are enforced.** See the next section.
2. **Development moves forward.**
3. **The broader project's philosophy is followed.** The inherited
   doctrine in `kernel/docs/` and `platform/docs/` remains the default way
   of working. The owner may set a rule aside for the sake of progress, and
   says so here when doing it.

## Security properties

Priority 2 never buys an exception to these. A change may not weaken,
skip or silence one of them to make development easier, on any target.

ABSD has no single security charter. The first five properties below are
the ones its design page (`https://absd.dev/design/`) states; the last
three come from the inherited kernel documents.

- **Isolation.** Every program is a separate process in its own address
  space. A process can act only on itself and its own children.
- **Spawn, not fork.** A child's authority is exactly the handle list
  written at the call site. Nothing reaches a child because its parent
  happened to hold it.
- **Handles and rights.** A process reaches kernel objects only through
  handles in its own table. A stale, guessed or wrong-kind handle is
  refused, and so is an operation the handle's rights do not cover. There
  are no user IDs and no ambient privilege.
- **Authority only narrows.** Rights can be dropped and never added.
  Parentage, adoption by init, a PID or a restart never grants a right.
- **Fail closed.** Where the system cannot tell which state it is in, it
  refuses rather than guesses.
- **Hostile userspace is contained**, as specified in
  `kernel/docs/HOSTILE-USERSPACE.md` and checked by
  `make -C kernel hostile-test`.
- **A user page is never both writable and executable.**
- **A test init is never embedded as the production init**, and an
  ordinary build refuses test-only boot modes
  (`kernel/docs/INIT-TEST-SEPARATION.md`).

Where a target has no check for one of these, the documents say that the
property is unchecked there. They do not describe it as holding.

## Scope

- **ARM64 is a first-class development target**, alongside x86-64. This
  sets aside upstream's position that the ARM64 port exists only to run
  one fixed workload for comparison with x86-64.
- **The interactive ARM64 serial shell is admitted** (the `arm64-shell`
  profile).
- **Booting on physical ARM64 hardware is a goal, but not a current
  one.** The fork has no such hardware and expects none before January
  2027. Until then the ODROID-M1 section of `kernel/docs/ARM64.md` states
  direction only: nothing here has run on a physical machine.
- The Platform and the operator image remain x86-64 only.

## Acceptance

- The owner accepts changes. A change is accepted when the owner merges it
  to `main`, and not before.
- A passing check, a green CI run, or an agent or reviewer reporting that
  work is done is evidence for the owner to weigh. It is not acceptance.
- Work happens on feature branches.

Before a merge to `main`:

- Every change runs the full ARM64 pipeline (`make -C kernel
  arm64-check-full`).
- A change that touches code x86-64 also builds runs `make -C kernel
  check` and `make -C kernel smoke hostile-test` on an x86-64 host as
  well.

## Words for evidence

This fork makes no release claims. `supported` and `release-qualified`
are not used for anything added here.

A statement that something was built or tested names the commit, the host
and the command. A count of passing checks is given only where a stored
result carries it.

## AI contributions

Most of this fork, like its base, is written by AI coding agents directed
by one developer.

- Every commit that contains an agent's work names that agent, as author
  or in a `Co-Authored-By:` trailer.
- A review written by a model says so in the document, and names the
  model.

The commits made before this charter do not meet the rule. All are
authored as `opfuchs` with no trailer. By the owner's account they were
written by Gemini 4 Neon and GPT 6.3 Astra; which agent wrote which commit
was not recorded. History is not rewritten to add this, so this table is
the record:

| Commit | Subject | Agent |
| --- | --- | --- |
| `e66c9bf` | Restore the ARM64 kernel boot and add Apple Silicon development targets | Gemini 4 Neon or GPT 6.3 Astra |
| `91b97d1` | Boot and test an interactive ARM64 serial shell under QEMU | Gemini 4 Neon or GPT 6.3 Astra |
| `9812bea` | Fix ARM64 exception decoding, builds and serial input and run the review suite in CI | Gemini 4 Neon or GPT 6.3 Astra |
| `7038088` | Give the native ARM64 process-table tests enough thread stack on Linux | Gemini 4 Neon or GPT 6.3 Astra |
| `cedc970` | Check UART hardware errors in shell property tests and fuzz shell_line | Gemini 4 Neon or GPT 6.3 Astra |
| `92df26a` | Add root .gitignore, repo hygiene guard, and repo-relative JSON paths | Gemini 4 Neon or GPT 6.3 Astra |

`kernel/docs/ARM64-REVIEW-NOTES.md` is a model's review. The commit
message of `9812bea` attributes it to Gemini Neon; the file itself does
not say so.

## Licence and changes

The licence is unchanged: Apache-2.0 for first-party source, as
`LICENSING.md` describes. Third-party files keep their own licences.

This charter and the Git history are the record of what the fork changed.
Changed files carry no notice of their own. The changed files are those
listed by:

```sh
git diff --stat 707914f..HEAD
```

## Known gaps

Recorded on 2026-12-14 at commit `96c36e2`.

- **x86-64 gates not run.** The fork changed code that x86-64 also
  builds: the scheduler, the syscall layer, the foreign-call layer, and
  the `shell`, `trap`, `hello-b` and init bootstrap programs. Neither
  `make -C kernel check` nor `make -C kernel smoke hostile-test` has been
  run on the fork.
- **No hostile-userspace gate on ARM64.** The `hostile` boot mode exists
  only in the x86-64 kernel.
- **ARM64 init identity unchecked.** `kernel/build.rs` skips the init
  profile check when building for ARM64.
- **Manifest describes the base.** `SOURCE-MANIFEST.toml` records kernel
  tree `dac92a6…` with 975 files. `kernel/` here is a different tree with
  983 files. `tools/check_inputs.py` still prints `PASS` in a Git
  checkout, because it compares trees only in an extracted archive. The
  manifest is kept unchanged as the record of the base.
- **ARM64 records suppressed.** `INIT SPAWN OK`, `SHELL CONSOLE BLOCKED`
  and the user preemption traces are switched off on ARM64.
- **New unsafe code not reviewed to the fork's standard.** The 11 unsafe
  blocks added under `kernel/src/arch/aarch64/` carry no safety comments.
