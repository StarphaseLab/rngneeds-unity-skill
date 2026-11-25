# RNGNeeds Unity Agent Skill

This repository contains the `rngneeds-unity` agent skill.

It helps compatible AI coding agents give better **RNGNeeds-specific** answers for gameplay randomness in Unity, especially when a prompt involves `ProbabilityList<T>`, `ProbabilityItem<T>`, `PLCollection<T>`, depletable lists, repeat prevention, probability influence, seeding, or debugging surprising pick behavior.

## Version

The skill matches **RNGNeeds v1.2**, which requires **Unity 2022.3 or newer** (Unity 6 and Unity 7 included). Projects on older Unity versions stay on RNGNeeds v1.1, which is frozen. The public runtime API is unchanged between v1.1 and v1.2, so the code guidance also applies to v1.1; the v1.2-only parts are the inspector, drawer settings storage and Preferences notes.

## What it helps with

The skill is designed to improve agent responses for tasks such as:

- choosing the right RNGNeeds mechanic for a gameplay problem
- implementing `ProbabilityList<T>`, `ProbabilityItem<T>`, and `PLCollection<T>`
- handling depletable lists, repeat prevention, and probability influence
- debugging surprising result counts and selection behavior
- explaining RNGNeeds concepts in a designer-friendly way

## Design goals

- favor the correct RNGNeeds mechanic before writing code
- stay grounded in real RNGNeeds API names and behaviors
- avoid generic Unity randomness advice when the problem is specifically about RNGNeeds
- highlight important gotchas such as disabled items still occupying probability space and `PickValue()` returning `default(T)` on failure

## Repository layout

```text
rngneeds-unity/
  SKILL.md
  references/
```

The actual skill lives in the `rngneeds-unity/` folder.

## Local packaging

If you want to build a `.skill` distributable archive locally, run the `package_skill.py` script from any copy of Anthropic's `skill-creator` skill (it validates `SKILL.md`, then zips the folder). Run it as a module from the skill-creator folder:

```bash
cd <path-to>/skill-creator
python -m scripts.package_skill <path-to-repo>/rngneeds-unity <path-to-repo>/dist
```

This creates `dist/rngneeds-unity.skill`. The `dist/` folder is not committed.

## Notes

- This repository is the source of truth for the skill contents.
- The skill itself is intentionally lean: agent instructions in `SKILL.md`, with focused supporting material in `references/`.
- User-facing docs, release notes, and installation pages should live in GitHub Releases or the main RNGNeeds documentation site rather than inside the skill folder.
