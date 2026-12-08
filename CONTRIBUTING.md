# Contributing

```text
                          .-"""-.
   run the tests first   / .===. \
   under both bashes    \/ 6 6 \/
                      __( \___/ )__
```

Thank you for looking. The kit decides whether CI may skip a job, so a change here is a change to the trust code of every repository that vendors it. That is the reason behind every rule below.

## Running the kit's tests

From the top of a clone:

```sh
bash kit/tests/run                    # every family that needs no Docker daemon, on shims
bash kit/tests/run --list             # the family names
bash kit/tests/run --family plan      # one family
bash kit/tests/image                  # the base image and the entry script, against your Docker
python3 kit/tests/plants              # one planted defect per family; each must turn its family red
```

`tests/run` needs bash and `python3`. Two groups of tests need a little more: the runner-only ones need bash 4.2 or later, and the workflow check's tests need a `python3` with PyYAML. Where either is missing, the harness prints a `NOT RUN` line for those tests rather than passing them, so run it at least once somewhere that has both (the kit's CI does). `tests/image` needs Docker running. Its first build compiles bash 3.2.57 and installs the base image's packages, which takes several minutes; later runs reuse Docker's build cache. It never starts, stops or reconfigures Docker, and it removes the images it tagged. Each harness prints `ok:` or `FAIL:` for each case and `NOT RUN <leg>: <reason>` for anything your platform cannot run, and exits 0 only when every case passed. Exit codes are read directly, never through a pipe.

A change that adds or alters a rule comes with a test case that fails without the change and, when a single deleted line could silently remove the rule, with a planted defect in `kit/tests/plants`. A test that has only ever passed proves nothing until you have seen it fail.

The kit's own workflow runs the following on every pull request: `bash -n` over every bash file under `kit/`, `bash kit/bin/check-manifest --file kit/tests/fixture/manifest --no-vendor-check`, `python3 kit/bin/check-host kit/`, `python3 kit/bin/check-workflow --fixture kit/tests/fixture/workflows/`, then `bash kit/tests/run` and `bash kit/tests/image`. Run the same before you open a pull request.

## The host side is bash 3.2

The scripts that run on a developer's workstation (`kit/bin/local-ci`, `kit/bin/pre-push`, `kit/bin/container`, `kit/bin/keys`, `kit/bin/kit-update`, `kit/bin/check-prereqs`, and the functions of `kit/lib/keys.sh` they call) have to work under the macOS `/bin/bash`, which is version 3.2, as well as under anything newer. The hook shim and the Makefile run whichever `bash` is first on `PATH`, so the same file meets 3.2 on one machine and 5.x on the next. In those files:

- no `declare -A`, `mapfile`, `readarray`, `${x,,}`, `${x^^}`, `[[ -v`, `wait -n`, negative subscripts or `coproc`;
- only the commands on the host allow-list ([kit/README.md](kit/README.md) §2.2); anything that needs a parser runs inside the job image instead;
- every child shell is started as `"$BASH"`, never as whichever `bash` happens to be on `PATH`.

`python3 kit/bin/check-host kit/` enforces this and fails on any finding. The scripts that only run on the CI runner (`plan`, `record`, `prune`) may use bash 4.2.

## Shellcheck, by hand

Shellcheck isn't in the kit's CI yet, because the version on the runner floats. Run shellcheck 0.11.0 on every shell file you changed and paste its exit code into the pull request:

```sh
shellcheck --version          # must say 0.11.0
shellcheck kit/bin/<file>     # exit 0
```

## Documents

`DESIGN.md` is the design reference and `kit/README.md` the reference for the commands and the manifest. Code comments cite their sections as `DESIGN.md 6.2` or `pattern 6.2`, so keep a section's number when you change its text. A change to `kit/README.md` changes the hash of the `kit/` tree, like any change under `kit/`.

## How we write

These documents are read by people who have never seen this project, so they are written the way a careful colleague would explain things across a desk. When you add or change text:

- Write for a stranger, in plain British English. Short sentences, one idea each. "You" for the reader, "we" for the maintainers.
- Say what a thing does and what happens when it fails. "The check compares `ci/kit` with the tree hash in `ci/KIT-VERSION` and fails if they differ", not "the lint holds `ci/kit` equal to the tree".
- Introduce a term once, in ordinary words, then use it consistently. DESIGN.md §2 is the glossary; don't invent a second name for something it already names.
- Give the reason in words. A rule without its reason gets argued about at every review, and a rule stated as a slogan ("refuse, never skip") needs the sentence after it that says what that means here.
- Keep code identifiers, commands, file names and every sentence a program prints exactly as they are. Tests hold the printed sentences, and a reader who copies a command needs it to work.
- No capitals for emphasis in the middle of a sentence. Bold the term being defined, once.
- Keep internal records out of the public repository: review notes, build plans, token costs, who built what. The documents describe the kit as it is, not how it was made.

Some words from the kit's earlier drafts, and what to say instead:

| Instead of | Say |
|---|---|
| fence, lint | check (the workflow check, the manifest check) |
| arm (of the trust check) | side (the CI side, the local side) |
| arm (of the test script) | section |
| verdict, verdict script | result, or pass and fail; the test script (which the manifest calls the adapter) |
| the residual | the trust paragraph, or what a local record does not prove |
| the landing | the first pull request |
| red once, proven red-once | the test has been seen to fail without the fix |
| X holds Y to Z; X names Y | X requires Y to equal Z, X checks Y; X lists Y, X gives Y |
| moves keys | changes keys |

The quokkas stay.

## How a release is cut

1. **The release pull request** adds a new entry at the top of `CHANGELOG.md`: the tag, the date, whether it changes keys (every release does, because `ci/kit` is in the key of every job that runs through the test script), what adopters need to do, and the hash of the `kit/` tree the tag will contain, written in place of its placeholder. The tag points at that pull request's merge commit, so the entry in the tagged commit carries the hash. `CHANGELOG.md` sits outside `kit/`, so writing the entry doesn't change the hash it records. Nothing else under `kit/` changes after the entry is written. At the first release, the same pull request fills in the release signer's line and fingerprint in [README.md](README.md), under "Releases and the release signer". Check the hash before you push:

   ```sh
   git rev-parse HEAD:kit
   ```

2. **The tag**, once that pull request has merged. Work from a clone whose `user.signingkey` is the release signer's key, the one README.md publishes and adopters list in `ci/KIT-SIGNERS`. Make a signed, annotated tag on `main` whose message starts with exactly `quokka-ci-kit <tag>`:

   ```sh
   git fetch origin main
   git tag -s v1.2.3 origin/main -m "quokka-ci-kit v1.2.3"
   git push origin v1.2.3
   ```

   `kit-update` accepts nothing else as a release. It refuses a lightweight tag, a tag whose message doesn't start with that line, a tag whose own name differs, and a commit that isn't on `main`. Protect `refs/tags/v*` with a tag ruleset: creation by the release signer only, no updates, no deletions.

3. **Verify it before anyone vendors it**, from any clone that has a `ci/KIT-SIGNERS`:

   ```sh
   bash kit/bin/kit-update --verify-only v1.2.3
   ```

   It prints the five `KIT-VERSION` lines. The `tree` line must equal the one in the CHANGELOG entry, which is `git rev-parse v1.2.3^{commit}:kit`.

4. **Publish it as a GitHub Release**, once step 3 has passed. A tag on its own tells nobody. People who watch the repository are notified of Releases, and the repository's front page shows the latest one. Attach an archive of `kit/` taken from the tag, with a signature made by the release signer's key, and use the release's `CHANGELOG.md` entry as the notes:

   ```sh
   git archive --format=tar.gz -o quokka-ci-kit-v1.2.3-kit.tar.gz v1.2.3 kit
   ssh-keygen -Y sign -f ~/.ssh/id_ecdsa -n file quokka-ci-kit-v1.2.3-kit.tar.gz
   gh release create v1.2.3 --verify-tag --title "quokka-ci-kit v1.2.3" --notes-file notes.md \
     quokka-ci-kit-v1.2.3-kit.tar.gz quokka-ci-kit-v1.2.3-kit.tar.gz.sig
   ```

   Give `ssh-keygen` the path of the release signer's private key, or of its public half if the key is in your SSH agent. `--verify-tag` makes `gh` stop when the tag isn't on GitHub yet, so this step can't create a tag by accident. `notes.md` holds the CHANGELOG entry, then the commands a reader needs to check the archive. Copy that part from the previous Release and change the version, the tree hash and the archive's SHA-256.

   The signature is made in the `file` namespace, because it signs a file and not a git object. The signer line in [README.md](README.md) is limited to git objects (`namespaces="git"`), so it refuses this signature on purpose. The notes give the same key on a line with `namespaces="file"`.

   The archive is for reading or mirroring a release without cloning the repository. Adopters still take a release with `kit-update`, which checks the tag itself.

A release candidate (`v1.0.0-rc.1`) is cut the same way through step 3, and gets no GitHub Release. The final release is tagged on the same `kit/` tree as the last candidate, once an adopter has run that candidate successfully, so nobody has to re-test twice for one release.

## Changing the release signer

An adopter's `kit-update` accepts a release only when its tag is signed by a key that their own `main` lists in `ci/KIT-SIGNERS`. So a new key can't simply start signing: every adopter would refuse the next release, and the only way to learn the new key would be to trust a web page. The change takes two releases instead, and in between the old key vouches for the new one.

1. **Add the new key to the release signer's GitHub account** as a signing key, so that the commits and tags it signs show as verified.

2. **Cut a release, signed by the old key, that publishes the new one.** Its pull request adds the new key's line and fingerprint to [README.md](README.md), under "Releases and the release signer", beside the old ones, and says there which key signs which releases. Its `CHANGELOG.md` entry gives the new line and tells adopters to add it to `ci/KIT-SIGNERS` in a pull request of their own. Sign the tag with the old key. The tagged commit then contains the new line, so an adopter who has checked the tag with the key they already trust can read the new line from that commit. If nothing under `kit/` needs to change, leave it alone: the release then changes no keys, and nobody has to vendor it.

3. **Wait until adopters have had time to add the line.** A release signed by the new key is refused by every adopter who hasn't, with `is not signed by a key that ci/KIT-SIGNERS lists`.

4. **Cut the next release with the new key.** Set `user.signingkey` to the new key before you make the tag, and sign the Release's archive with it too. The pull request removes the old line and fingerprint from README.md, and its entry tells adopters to delete the old line from `ci/KIT-SIGNERS`, again in a pull request of its own. An adopter who keeps the old line can still take the release, but goes on trusting a key that no longer signs anything.

5. **Retire the old key** once that release is out. Earlier tags keep their signatures and still verify against the old line, for anyone who wants to check one.

Between steps 2 and 4, README.md shows two lines, and a new adopter puts both in `ci/KIT-SIGNERS`. Run step 3 of "How a release is cut" for both releases from a clone whose `ci/KIT-SIGNERS` holds both lines.

**If the old key is lost, or someone else may hold it,** it can't vouch for anything. Publish a security advisory on the repository, replace the line in README.md, and ask adopters to confirm the new fingerprint through a second channel before they change `ci/KIT-SIGNERS`, as they would the first time they vendor.

## Versioning

- **MAJOR** means adopters have to do something: the manifest format (`manifest v2`), the test script's contract, the key formula or a predicate sentence has changed. A predicate sentence is something the plan decides by and your workflow reads: a decision value, the name or meaning of an existing output, or the outcome of a trust check on a record an earlier release wrote ([kit/README.md](kit/README.md) §5.1).
- **MINOR** adds something optional: a new directive, kind or scanner. Nothing an adopter has written needs to change.
- **PATCH** changes no interface: a fix, or a bump of the base image's digest.

Every release, patches included, changes the key of every job that runs through the test script, so every adopter re-tests once per upgrade. Say so in the entry.
