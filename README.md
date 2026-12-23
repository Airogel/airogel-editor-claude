# Airogel Editor for Claude

![Airogel Editor icon](assets/icon.png)

Build browser-based 3D games in [Airogel Editor](https://airogeledit.org/) by talking to Claude. Claude can create projects and scenes, add models and materials, write Lua scripts, set up multiplayer, check a game for problems and publish it when you ask.

## Get started

1. Install the plugin.
2. Connect Airogel Editor and sign in to your Airogel account.
3. Tell Claude what you want to make.

## Try asking

- Show me my Airogel projects.
- Make a small platformer with three coins to collect.
- Add a red cube to my scene and show me the saved result.
- Check my game for publishing problems, but don't publish it.

## What's included

- **Airogel Editor connector:** gives Claude access to the projects in your Airogel account.
- **Build an Airogel game skill:** teaches Claude how to build, check and publish a game.

Simulations and screenshots need the scene open in an Airogel Editor tab. Some features depend on your Airogel plan.

## What Claude can do in your account

The Airogel Editor connector acts as you, within the permissions you approve when you sign in. It can read your projects, and its tools can also:

- **Create and change:** projects, scenes, objects, materials, shaders, scripts, assets, multiplayer settings, saved library items and private planning notes. `scripting_run_editor_lua` runs a Lua script in your open Airogel Editor tab, which can create, change or delete scene objects.
- **Delete and overwrite:** scenes, objects, materials, shaders, scripts, assets and saved library items. Restoring a checkpoint replaces the current project, and merging a branch changes the main version. Some deletions can't be undone.
- **Publish:** put a game online at a public web address, update a live game, or take one offline. The tools can also claim or remove a custom domain for a published game.
- **Send:** file a support request, which emails your message to Airogel support. The tools can also import a file from a web address you give, and start online multiplayer test rooms.
- **Spend:** the AI layout planner (`spatial_plan_layout`) uses your plan's AI allowance, then your prepaid Airogel credit. Multiplayer tests use your plan's test minutes. After that they use credit only if you turned that on in Airogel. No tool can buy a plan, add credit or charge a card.
- **Give access through links:** create a temporary upload link that lets anyone who has it add files to a project, a temporary editor link that lets anyone who has it edit that project, or an invite link that studio members can use to join a multiplayer test. Treat these links as private. No tool can add studio members, change their roles, or change who is invited to a published game.

The included skill tells Claude to publish only when you ask, and to check with you before taking a game offline, deleting content you made, restoring a checkpoint or sending a support request. You can also set which tools need your approval in Claude, and disconnect at any time from **Connected apps** in your Airogel account menu.

## Your data

The plugin sends your requests' project details, scripts, assets and settings to Airogel at `app.airogeledit.org`, using the account you sign in with. The plugin runs no code on your computer. Airogel stores the projects, assets and support messages you create through it, as described in its [privacy policy](https://app.airogeledit.org/privacy) and [terms](https://app.airogeledit.org/terms).

## Help

Visit [Airogel support](https://airogeledit.org/support) or read the [setup guide](https://docs.airogeledit.org/docs/mcp-setup).
