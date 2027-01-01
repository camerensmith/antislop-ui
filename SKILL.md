---
name: antislop-ui
description: Remove AI slop from UI and keep it out. Use when building or reviewing game HUDs, menus, inventories, shops, settings, tutorials, or other interfaces, or when asked to "deslop" a screen.
---

# AntiSlop UI

Apply these rules to every UI you build or change. To clean up an existing screen, check it against each section, fix each violation, then delete more.

Use this skill for design, restyling, and cleanup across game screens and other interfaces, including components, forms, tables, charts, and UI copy.

If the project's own design rules conflict with these, follow the project.

## Usage modes

- **Planner.** Define the player task, platform, input methods, and game state. Decide what belongs in the HUD, a contextual prompt, a tutorial, or an on-demand reference. Outline the smallest complete flow, from action through feedback and recovery, with a playtest checklist.
- **Auditor.** Review the supplied screens or flow against this skill. Report the location, observed problem, player impact, and smallest useful fix. Prioritize gameplay blockers and label anything that requires a playable build to verify. Apply fixes when the request includes implementation.

## Game UI/UX design

Design for console, PC, and mobile. Make the interface feel like an extension of the game world. Every element earns its space by helping the player understand the game, act, or confirm a result.

- The player's attention is on the game. Protect what they need to see, especially during high-pressure play.
- Prioritize speed for decisions made during play. Teach the route to less urgent actions and make them easy to find again.
- Treat feedback as a core function. If players misread health, ammo, cooldowns, or threats and fail as a result, fix the presentation.
- Use the placements, timings, and settings below as defaults for the mechanics and platforms that support them. Verify them in the actual game and adjust for its camera, pace, hardware, and rules.

### Start with the next decision

- For each screen or state, identify what the user came to do, what they need to know now, and what action moves them forward. Make that information and action the easiest things to find.
- Start with the smallest complete flow. Include the controls and feedback needed to finish it, including errors and recovery. Add another label, panel, or menu only when a concrete task or observed confusion calls for it.
- Rank information by urgency and frequency. Keep urgent status and frequent actions in predictable places. Reveal occasional controls and optional detail when they become relevant, with a clear way to find them.
- When something feels crowded, remove or regroup low-value items before tightening spacing or shrinking text. Preserve readable type, clear focus, and usable targets.

## HUD design

Before adding or changing a HUD element, answer these questions for the gameplay state where it would appear.

- If this element disappears, what would the player misunderstand, miss, or be unable to do in time?
- Could a short tutorial teach this when the player first needs it? Would they still need a reminder during play?
- Can the player easily find the current control layout and bindings using the same input method they play with?
- What can wait until the player asks for it? What can be omitted entirely?

Use the answers to decide where the information belongs. Keep ongoing, time-sensitive information visible. Show situational cues when they apply, teach learnable actions in context, and put lookup details in a reachable reference. Start with the essential set and add cues where playtesting reveals confusion.

### Information hierarchy

| Tier | What belongs there | When to show it |
|---|---|---|
| 1. Survival | Health and shields, current weapon ammo or resource, immediate threats and damage direction | Keep survival status visible whenever it matters. Surface immediate threats as soon as they occur. |
| 2. Tactical | Minimap or compass, objective markers, cooldowns, teammate status | Show during relevant play. Allow players to hide or simplify these cues where appropriate. |
| 3. Strategic | Full map, inventory, quest log, character stats | Open on demand. Keep these views out of persistent HUD space. |

### Placement and adaptive visibility

- Make low health and incoming damage noticeable at the current focus of play. Fade ammo when the weapon is stowed and ammunition no longer matters, hide objective guidance when the player is on track, and restore the minimap to its compact size in familiar territory.

- During play, show information the player can use at a glance. Give short-lived prompts and notifications room to appear without covering the play area or each other.
- Put persistent information in stable peripheral positions. Follow familiar genre placement when it fits. Bottom-left health and bottom-right ammo are starting points for first-person shooters.
- Place urgent warnings and interaction prompts near the focus of play, clear of the target and reticle. Consider top-center for objectives, score, and timers. Use screen-edge indicators for off-screen threats, damage direction, and objectives.
- Define when each element appears and disappears. Show ammo while a weapon is drawn, fade full health when the player is safe, bring back an objective marker when they stray, and expand the minimap in unfamiliar areas where helpful.
- If many indicators are genuinely urgent at once, simplify the underlying decision or group the few signals the player needs to read together.

### In-world and screen-space UI

- Use diegetic UI, which exists inside the game world, for simple signals that support immersion. A physical gauge can fit simulation, horror, or immersive play if it stays legible at the actual camera distance and angle.
- Use a stable screen-space HUD for exact, urgent, and comparison-heavy information. Competitive, role-playing, and strategy games often benefit from this clarity. Keep overlays clear of action and test for clutter in motion.
- Mix both where useful. The world can show simple cues such as visible damage on a character. The HUD can carry exact counts, maps, and alerts that must stay readable if the source leaves frame.

## Menus and controls

Keep menus shallow. Aim for a maximum of three levels and make the common action take the fewest inputs. Highlight Continue by default when a valid save exists. Give every screen a visible way back or out. Target usable transitions in under 200 ms and acknowledge input immediately if data takes longer.

```text
Main menu
  Continue / New Game / Load
  Settings
    Audio / Video / Controls / Accessibility
  Extras
  Quit
```

- Group related settings. Add a submenu only when the choices form a useful group. Preserve the player’s place when they return.
- Keep information that changes the current choice visible. Put optional lore and detailed stats in the item’s detail view.

### Button hierarchy and context switching

- Keep directly comparable choices together when the player can scan their differences. Group or filter large sets and make the way to reveal more visible. Use submenus when they make the decision easier.
- Center the content of each standard button horizontally and vertically within its visible bounds. Center the label, icon, and input glyph as one group. For a button with only an icon, center the icon itself. Use a consistent intentional alignment for navigation and list rows.
- Check every button in context across supported sizes, input methods, and states, including focus, press, disabled, and loading where applicable. Check the longest localized label and verify that icons, labels, and hit targets stay aligned as states change.
- Apply the same centering and review to tabs, chips, pills, badges, and other enclosed UI elements. Center the label and icons as one group within the visible bounds, with balanced padding. Use deliberate alignment for containers with separate fields or controls.
- Give the current task at most one primary action. Use secondary styling for an alternative in the same task. Use a quiet tertiary control for optional help or details. Keep Back and Cancel easy to find.
- Keep related buttons in one group. Stack them when labels or touch targets need more room. Align edges, use consistent spacing, and keep the visual order and focus order in sync. Avoid nested stacks, competing filled buttons, and unrelated actions in the same group.
- Keep button roles, order, and confirm/back bindings stable across equivalent screens. Update the primary action only when the task visibly changes. Update its label and input hint together, and keep status changes from moving the other buttons.
- Make context switches explicit. Label the destination or consequence before leaving the current task. Preserve selection and scroll position on return, restore focus, and require a fresh press before the new screen can confirm an action.

### Pause menu

- Use one input to open pause and one to close it. Default focus to Resume.
- Where play can pause, freeze gameplay and pause gameplay audio. Make the state clear with a Pause label and a dimmed background or subdued blur that preserves readability. In live play that continues, indicate that clearly and keep critical information visible.
- Keep Resume, Settings, Map, Inventory, and Quit as applicable. Keep splash screens, ads, and promotions out of the pause flow.

### Settings essentials

Provide this baseline wherever the mechanics and platform support the option. Make the current value clear, save changes, and verify that they take effect.

| Group | Settings |
|---|---|
| Video | Resolution, fullscreen/windowed/borderless mode, VSync, frame-rate cap, brightness, and field of view for first- or third-person cameras |
| Audio | Master, music, effects, and dialogue volume, plus a subtitle toggle |
| Controls | Full keyboard and controller remapping, separate sensitivity controls, invert Y, and hold/toggle controls for aim, crouch, and sprint |
| Accessibility | Color-vision options, subtitle size, screen-shake intensity, aim-assist strength where supported, and hold or toggle alternatives to repeated presses |

### Control behavior

- Wire each visible control to the action it promises. Verify that settings apply and persist as intended, and that actions update the game state they show.
- Make the full row clickable, with a cue that is visible before hover.
- Show a summary first, and cap long lists with "Show more".
- Use one skeleton that matches the final layout. Never chain skeletons or flash an empty state while loading.
- Use one filled primary button per view.
- Never nest modals. Find or propose a different mechanism.

Browser-based menus use the URL for shareable state.

- Keep tabs and filters in the URL so views are shareable and survive a refresh.

## Tutorials and onboarding

- Start the opening with movement alone where movement is the first task. Keep early practice safe enough to try, fail, and retry. Use visible cause-and-effect cues, such as scorch marks near a hazard, before adding explanatory text.

Fix confusing game design before adding instructions. Teach through play wherever possible. Let players skip and replay tutorials, especially on repeat runs.

1. **Implicit teaching.** Guide attention through constrained spaces, safe experimentation, NPC demonstrations, and environmental traces. A single usable exit teaches navigation, and a visible trail can lead to an optional path.
2. **Contextual prompts.** Show a short hint near a usable interaction. Use the active control scheme and let play continue while the hint is visible.
3. **Guided scenarios.** Introduce one mechanic in a controlled encounter where the player can practice without a costly failure.
4. **Explicit instruction.** Use short text or voice when the earlier steps leave something unclear.

- Clear a control hint when the player acts. Keep optional tutorials and reference material available to revisit.
- Start with three to five relevant encounters for repeated hints. Retire the hint when the player demonstrates understanding and keep interaction cues for actions they still need to discover.
- For a typical action-oriented opening, teach movement in the first 30 seconds, the primary action in the first five minutes, basic mechanics individually over the first 30 minutes, and combinations by the first hour. Introduce advanced systems and optional customization afterward. Match teaching to the first real need for each mechanic.

## Feedback and notifications

- Keep routine alerts static. For an important state change, use one brief cue and let it settle. Place urgent alerts near the current focus of play, keep them visible long enough to act, and distinguish alert sounds by rhythm or tone as well as volume.
- After a meaningful action, show the result and what it changes for the next decision. Keep long-term reward totals in their own view when they add nothing to the immediate feedback.
- On a critical hit, give stronger feedback than on a routine hit. Keep ordinary pickups from stacking effects. Respect separate audio, haptic, and visual settings and keep essential cues recognizable with optional channels off.
- After a death, show the outcome clearly, identify the damage source when available, and offer a useful retry cue when the cause alone does not guide recovery.

- Give each action immediate, proportionate confirmation. Use a visible cue such as an animation, effect, or HUD update. Pair it with audio and supported haptics when useful, and verify the game-state change. Use all four channels when the moment warrants it. Healing can update the health bar, play a short chime, and pulse the controller while the underlying health value changes.
- Explain failures. State what happened, show the cause, and make the next move clear through a retry hint, an adjustment, or a consequence the player can see and learn from.
- Scale effects with significance. Give major events stronger feedback and keep routine pickups and hits quiet. Allow reduced shake and particles, and keep targets, paths, and status readable during effects.
- Queue or batch low-priority notices, such as achievements, social updates, rewards, and item pickups. Show one at a time with a readable interval. Let urgent gameplay alerts surface promptly.

## Input and platform design

- Where practical, make controller menus usable with directions and two or three face buttons. For a radial menu, support a deliberate hold and stick selection, with clear focus and cancellation.

- Start with the primary platform's input. Use directional navigation and a small set of consistent buttons for controller menus. Consider a radial menu for quick analog selection. Provide tunable controller aim assist for shooters where the game mode supports it.
- On PC, support full keyboard navigation through menus and settings. Add direct hotkeys where they help, use pointer-friendly grids for precise selection, and make text chat easy to enter and leave if supported.
- For touch, keep targets well spaced and common actions within reach. Keep important gameplay clear of the controls and the player's hands.
- Update glyphs and prompts as active input changes. Show current remapped bindings, provide separate settings for each supported method, and test every menu and interaction with each method, including switching mid-session.
- Size console UI for couch distance, roughly 6 to 10 feet. Start with at least 24 px equivalent at 1080p for body text and 32 px for headings. Verify readability on a TV and increase sizes as needed.

## Visual design and copy

Make the hierarchy readable before adding decoration. Follow the game’s art direction and use the layout that suits each decision.

### Layout

- Treat F and Z scan patterns as observations. Start with the player's task and reading direction. For decision screens, check what they notice first, what they compare, and where they act. Use headings, grouping, and spacing to make that path clear.
- Use the original web-layout check of a 14-inch laptop and a narrow viewport. Keep the main content above the fold where the flow allows it.
- Let content determine widths and spacing. Use a shared spacing scale and larger gaps between groups. Avoid forcing every view into the same centered grid or repeating equally prominent card stacks for unrelated tasks.

- Use the proximity principle in all designs: related items sit close together, and larger gaps between groups give the page visual breaks.
- Put each control next to the thing it changes.
- Keep the primary action and its context visible together. Reflow rows or grids when space runs out. Respect safe areas where applicable and preserve readable labels and usable touch targets.
- For web layouts, keep the main content visible without scrolling on a typical laptop and check the layout at narrow widths.
- Give each view one dominant element. Use spacing, alignment, size, and weight to lead from that element to related information and the next action.
- Match the scan pattern to the task. Use a single top-to-bottom path for steps and short menus. For longer lists or text-heavy screens, lead each row or heading with its distinguishing words and align them on the same edge. Use consistent columns when players compare stats across items.
- Match reading direction and input focus order to the layout. Check them at supported sizes and in supported languages.
- Use the project's shared page container if it has one. Inside it, use the available width before wrapping or truncating, and don't add extra max widths to text. Short forms and standalone cards may cap their width.
- Put padding on the parent instead of on each child.
- Pick one alignment per section.
- Align items exactly, and give sibling controls the same size.
- Stacked blocks share column edges. A form above the table it adds to lines its fields up with the table's columns.
- Size table columns to their content and give the leftover width to one column. Don't spread cells so far apart that a row's action sits far from the value it changes.
- Never let a name, date, amount, or status wrap inside a table cell. Widen the column or truncate.
- For player-facing table text, show the full value. Widen the column or reflow the row when space runs out.
- Hide or style default OS scrollbars on inner lists and containers.
- No layout shift: reserve space for loading, hover, and selected states, and never change font weight on selection.

### Less UI

- Don't use emojis (such as 💸, 🔥, or ⚙️) as UI or navigation icons. Use a consistent icon set.
- Cut decorative motifs that compete with play, including default blue-to-purple washes, gratuitous neon, and stacked blur, shadow, and glow. Use game colors deliberately and reserve visual treatments for a clear purpose.
- Give control shapes a role. Avoid making buttons, badges, and containers all look like pills. Use one coherent set of icon shapes and line weights, with text labels where meaning is unclear.

- Be as minimal as reasonably possible. A page shouldn't feel busy or overwhelm the user.
- Delete low-value data: unnecessary counts or timestamps, KPI tiles, and share bars, unless the user can act on them.
- Use the fewest borders possible, and never nest them.
- Don't repeat a bordered input in every table row. Show the value as text with a caret, and draw the border on hover and focus.
- Never use a colored left border as an accent.
- Use a badge only for an exception the user must notice, never for the default case or plain metadata.
- Build hierarchy with type size and weight first. Use the game's palette as the base and reserve strong accents for actions, changes, and alerts that need attention.
- Keep routine destructive actions neutral until the confirmation. A column of red "Remove" links reads as a column of errors.
- Skip decorative glows, gradient text, glass panels, and pulsing indicators. Use stable, high-contrast surfaces for critical information over changing backgrounds.
- Skip decorative gradients on backgrounds, borders, and controls.
- Never use sparkle icons (such as `IconSparkles`). Pick an icon that matches the meaning.
- Use a consistent icon set with matching size and weight. Give functional icons, arrows, and status dots a clear meaning. Cut decorative ones and keep emoji out of controls.
- Hide a section that doesn't apply. Show an empty state with a CTA only when the user can add the missing data. If the empty state is valuable to nudge users to use a feature or upsell, it's fine to leave it.
- An empty state says what the user will get from the feature.
- Upsell, cross-sell, and promotional UI is an exception: it can use color, repeat a CTA, and show before the user can act on it. Don't hide locked features.

- Give each color a reason to be there. Keep decorative icons out of the navigation and decision path.

### Consistency

- Use color only for meaning. Build hierarchy with type size and weight first.
- Pick type that fits the game and stays readable. Keep a clear scale and a few weights. Avoid relying on one generic display treatment, heavy tracking, or a gradient headline to supply identity.

- Give each functional icon the same meaning across screens and modes.
- Reuse the existing component, and apply each change to all sibling pages.
- Give each view one strong visual anchor. Draw the palette, type, and icon style from the game's art direction. Use a small type scale and a few weights to distinguish headings, values, and labels.
- Show logos instead of words whenever possible for brands, dependencies, and integrations.
- Use monospace only for literal machine text (code, commands, IDs). Dropdown and menu options use the body font.
- Draw charts with straight lines and square marks. Always show isolated points.

### Text

- Keep all visible UI copy readable in full. Check buttons, tabs, chips, labels, headings, and body text for overflow, clipping, or truncation ellipses (`...` or `…`). Give text more room, reflow the layout, wrap where appropriate, or shorten the copy while keeping its meaning. Verify at the smallest supported size and with the longest localized copy.
- Use plain bullets, such as `•`, for short lists and numbers for steps that must be followed in order. Avoid emoji bullets and decorative markers such as `✨`, `🚀`, `❌`, and `✅`. Where a symbol conveys an actual state or action, use the game's consistent icon and provide a label when needed.
- Delete copy that adds no information needed to act. Put secondary explanations behind an accessible tooltip or help view. In ordinary forms, use one label and remove routine sublabels. Keep essential constraints and inline errors visible.
- Keep placeholder copy out of finished screens. Cut hype such as "Supercharge" and "Seamless" and replace vague calls to action with the actual verb. Reserve words like "Unlock" for real game actions.
- Don't invent placeholder metrics or stats such as "6,545+ happy customers" or "7x faster". Show real data or the actual product UI.

- Keep the action, cost, and effect. Name what the user can do, show the price or time when it applies, and state what changes. Keep any requirement or downside that affects the choice.
- Keep action, cost, and effect together. Use short phrases and exact values when known. Align equivalent fields across comparable choices.
- Cut the exposition. Delete preambles, repeated status, explanations of obvious controls, and flavor text from decision screens. Place optional narrative or background where users can explore it.
- Skip the default line of tiny grey text under headings, cards, fields, and buttons. Delete it if it repeats the label or adds filler. If it carries a cost, effect, requirement, or error, put that information next to the relevant control at a readable size and contrast. Use muted styling for genuinely secondary details.
- Remove em dashes from UI copy. Use a short sentence, a comma, or a line break where it helps. Delete the aside if it adds nothing.
- Use words customers understand, with one term per concept on every surface. Don't leak codebase details or tech jargon into the UI unless the tech jargon is important to the product.
- Define shared terms once in a tooltip or help view reachable with every supported input. Keep instructions, requirements, and consequences visible at the choice.
- Show each fact once per page.
- Give each HTML input one clear label. Add help text only when the user needs a constraint or example to enter a valid value. Show errors next to the field with a clear way to fix them.
- Write plain, literal copy. No slogans, cute headings, or "X, not Y" phrasing.
- Buttons name the exact action ("Create X", not "Submit").
- No eyebrow labels, zero-padded numbering ("01", "02"), or all caps.
- Never join words with separator characters (`word · word`, `a | b`). Use a layout that fits the content.
- Don't use decorative or unusual characters such as `¶` or `§` in headings or lists.
- Use actual game values for prices, odds, timers, and rewards. Label sample values in prototypes and omit invented player counts or rankings.

- In non-game UI, show real metrics and the actual interface. Omit invented proof, usage figures, or performance claims.

### Naming

- Review names side by side where players choose or compare them. Check for repeated roots such as Meridian, Kestrel, or Sentinel, interchangeable modifiers, and titles with the same cadence.
- Ground each name in a detail players can recognize, such as its function, location, or the people who use it. Give related items a shared naming convention when it helps recognition.

## Review and playtesting

Walk through the game in motion and check the common failure patterns before delivery.

### Common problems and fixes

| Avoid | Fix |
|---|---|
| Persistent controls for occasional actions | Keep urgent status in stable positions. Show occasional controls when relevant or requested. Keep the play area clear. |
| Side panels explaining spatial consequences | Preview range, targets, or affected areas on the playfield where the player acts. Keep markers legible and clear of the action. |
| Buried or unexplained blocked actions | Show the missing resource or requirement beside the choice. On a failed attempt, state the cause and how to proceed when possible. |
| Too many menus or lost focus on return | Give each menu one job and put common actions first. Make Back or Close easy to find and restore focus when returning. |
| Persistent tutorials or stale input hints | Show a short hint when the action is available. Use the active input binding and clear the hint when it stops applying. Make tutorials easy to revisit. |
| Interchangeable cards or ornament on every row | Use rows or a compact grid for comparable options. Use shapes and borders to distinguish controls, groups, and overlays. Reserve shadows for layers that sit above the screen. |
| Hover-only controls, colour-only states, or shifting focus targets | Keep controls visible and focus clear. Pair colour with a label, icon, or shape. Use highlights or outlines that keep targets in place. |
| Decorative loops, bouncing options, and delayed input | Use brief motion for state changes, spatial continuity, or feedback. Keep focus and layout stable, accept input as soon as the control is ready, and preserve feedback with reduced motion. |
| HUD covering the current play area | Identify what the player watches in each gameplay state. Keep overlays clear of it and group indicators players check together. |
| Adding a widget for every signal | Use a legible in-world cue when it works. Give critical cues a stable HUD fallback if they can be obscured or go off-screen. |
| Unclear input or progress | Acknowledge input immediately. Show pending and completed states separately for slow actions. Make essential feedback perceivable with sound off. |

### Process

- Run or build and launch the actual game. Check the HUD, menus, and overlays at every supported screen size, resolution, aspect ratio, and orientation that applies. Verify that UI elements do not overlap, controls and their hit targets remain fully visible and usable, and labels have clear padding from screen and container edges. Fix issues and recheck the affected sizes in the running game.
- Critique your own screen, then delete more, before showing it.
- Measure contrast in each shipped theme and over representative scenes. For web UI, use WCAG AA as a baseline: 4.5:1 for normal text and 3:1 for large text and essential control boundaries or icons.
- Test motion with reduced-motion settings. Keep routine state transitions short, preserve feedback, and avoid scaling or lifting rows under the current input target.

- For a large redesign, draw about 3 structurally different options in a design tool (Paper, Figma, Subframe) if one is available, then wait for a choice before coding.
- If there are any helpful design MCPs installed, then use those to do product research.
- Check the screen in context before showing it. At a glance, can a player find the important information and the next action? During play, does the HUD stay readable without covering what the player needs to see?
- Hide the small grey copy during review. Delete filler, move essential facts into the main layout, and make definitions available on demand.
- Walk the common path with each supported input. Check dense screens, intermediate sizes, long localized labels, and the farthest intended viewing distance. Test contrast and focus over representative scenes and in every shipped theme.
- Check empty, pending, failed, and completed states where they occur. Verify the result in the game, including saved settings or changed resources, and show how to recover from failures.
- Trigger prompts, notifications, and expanded panels together. Check that their busiest combination leaves essential cues visible and controls usable, then check the layout with those overlays absent.
- Watch someone use a playable flow without coaching. Include an alternate path such as canceling or recovering from a failed action. Use hesitation and mistakes to decide what to cut or clarify.
- When removing UI, clean up any obsolete plumbing and zombie code.

## Sources

Visual and interaction guidance draws on [AntiSlopUI](https://github.com/Vanszs/AntiSlopUI) by Vanszs and [anti-slop](https://github.com/miqdadbadjuber/anti-slop) by Miqdad Badjuber.

Game UI guidance also draws on [Unity](https://unity.com/blog/video-game-ui-ux-basics), [Page Flows](https://pageflows.com/resources/game-ui-design-leveling-up-your-ui/), and [Nicolas Kraj](https://medium.com/@nicolaskraj/designing-efficient-user-interfaces-for-games-be20b516f1c2).

Guidance on attention and comparison draws on [UI Design for Guiding Human Gaze and Behavior](https://note.com/tsuki_nowa/n/n1af647955617?hl=en).
