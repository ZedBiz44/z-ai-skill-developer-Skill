# Proportional Packaging

## Lean

Lean skills do not need a special deployment package. A small repository folder may be installed directly when it contains only the files needed by the skill.

## Operational and Top Level Skill

Build a clean `dist/<skill-name>/` package tied to the approved GitHub commit.

```plain text
repository-root/
  README.md
  SKILL.md
  package-resources.txt
  agents/
  references/
  assets/
  scripts/
  dist/<skill-name>/
    SKILL.md
    only the approved runtime folders
```

Keep the repository README, research notes, activity logs, change records, and other authoring files out of the installation package unless the target platform requires them at runtime.

## Build and Check

- List approved runtime folders in `package-resources.txt`.
- Run `python3 scripts/validate_skill.py --repository .`.
- Run `bash scripts/build_package.sh`.
- Run `python3 scripts/validate_skill.py dist/<skill-name>`.
- Run the target platform's current official validator.
- Confirm the package contains only `SKILL.md` and the approved runtime folders.

## Install and Verify

- List the approved target agents and actual skill folders before installation. Include the operator's desktop or Codex copy only when authorized; label exclusions and blocked targets explicitly.
- Record each target's action: update, install, already current, excluded with reason, or blocked. Check local changes and preserve a recoverable prior copy.
- Record the approved source commit and package checksum. Replace the complete declared package, including its references and other runtime resources.
- Install on one test agent first and verify native discovery and a representative task appropriate to the change.
- Apply the user's existing approval to the agreed targets; obtain approval for any additional installation scope.
- Install the exact tested package on the remaining approved targets. Read back every installed file and compare all package-file checksums with the approved source.
- Keep a per-target receipt in the existing work record: agent, platform, actual path, action, source commit, checksum result, discovery/task checks and unresolved limits.
- Report installation, discovery and behavior separately. In Codex, new skills become available on the next turn; installation on disk is not proof that a new skill was discovered in the current turn.

For Top Level Skills, also verify the documented rollback method before wider installation.
