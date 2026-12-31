# Regression checklist (template)

Append the filled block to the end of every round. Two formats, pick by host.

## For hosts with a test suite (CLI, IDE)

```
[REGRESS]
Run the test suite before reporting. Paste the output summary.
Then check manually: <item 1>, <item 2>, <item 3>. Report each as pass or fail.
```

## For hosts without one (web build platforms, chat-only tools)

```
[REGRESS]
After this change, check each of the following and report it item by item:
1. <feature>: <what "works" looks like>
2. <feature>: <what "works" looks like>
3. <feature>: <what "works" looks like>
If any item fails, stop and report it. Do not fix it silently in this round.
```

## How to fill the list

- Start from the features you have already seen working yourself, not from what the agent claims works.
- Write the observable, not the intent: "the water marker is visible after charging" beats "aiming works".
- When a feature breaks and is fixed, keep its entry. The second break is more likely than the first.
- Keep the list under about ten items; if it grows past that, move the stable ones into the rule file.

## Why "stop and report" is in the template

An agent that silently repairs one regression can introduce a second one in the same round. Two changes per round means you cannot tell which change caused what.
