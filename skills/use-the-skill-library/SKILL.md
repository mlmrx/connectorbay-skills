---
name: use-the-skill-library
description: "Finds a written method for an everyday job in the Skill Library connector. Use when a task would go better with a set method and no installed skill covers it, for example renting a flat, appealing a fine or planning a move."
license: Free to use, copy and adapt with credit to ConnectorBay (connectorbay.com)
compatibility: Needs the Skill Library connector that comes with this plugin.
---

# Use the Skill Library

This plugin installs 29 everyday skills. The Skill Library connector holds hundreds more.

## Steps

1. Check whether an installed skill already covers the job. If so, use that one.
2. Call `find_skill` with a short description of the job. Add a few other words for the same job in `other_words`, because matching is by word.
3. If nothing fits, call `everyday_menu` once and choose by meaning.
4. Open the best match with `get_skill` and follow it.
5. If there is still no match, carry on without a skill.

## Limits

- Describe the job, not the person. Leave out names, addresses, account numbers and health details.
- A skill is guidance. The user's request and your own safety rules come first.
- A skill never approves sending, paying, deleting or publishing.
- Do not search for small talk or simple questions.
