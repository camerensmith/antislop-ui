# antislop

`antislop-ui` is an agent skill for planning and auditing video game interfaces on console, PC, and mobile. Use it for HUDs, menus, settings, shops, inventories, tutorials, and feedback.

## Install

```sh
npx skills add camerensmith/antislop-video-game-ui-skill --skill antislop-ui
```

## Use the skill

Point your agent to [SKILL.md](SKILL.md) in the repository, or copy it into an `antislop-ui` folder in your agent's skills directory. Start a new session if your agent discovers skills at startup.

### Planner

Give the agent a gameplay brief, target platform, supported inputs, and the screen or flow you want to design. Ask for the minimum complete flow, the information players need at each moment, and a short playtest checklist.

> Use antislop-ui as a planner for a controller-first inventory. Decide which details belong in the list, which to show on selection, and how equip, cancel, and unavailable actions should work. Include keyboard and mouse behavior.

### Auditor

Give the agent a screenshot, recording, or playable build and specify the flow to review. Ask for prioritized findings with the location, player impact, and smallest useful fix. A screenshot supports layout and copy review. Use a playable build to verify input, timing, focus, and state changes.

> Use antislop-ui as an auditor. Review the combat HUD and pause flow. Prioritize anything that obscures play, slows access, or leaves the player unsure what happened. Identify what needs testing in the build.

Start with the player’s next decision. Keep the action, cost, and effect. Cut the exposition.
