# Taskbar-Hide-Mod--Windhawk-
/*
# Taskbar Hotkey Toggle

A cleaner desktop, whenever you want one.

Hide the taskbar with a keyboard shortcut and keep it out of your way. When you
need it again, bring it back instantly or reveal it briefly without changing
your usual hidden/shown setting.

## Shortcuts

- **Ctrl + Alt + T** — Hide the taskbar or bring it back.
- **Ctrl + Alt + Space** — Briefly show the taskbar. By default, it hides again
after 5 seconds if your saved preference is hidden.

You can change either shortcut and the reveal time in the mod settings.

## When Windows starts

Choose what should happen when the mod starts:

- **Restore previous state** — Remember whether you last left the taskbar hidden
  or visible. This is the default. On the first run, the taskbar starts visible.
- **Always start hidden** — Keep the desktop clear from the start.
- **Always start visible** — Leave the taskbar available when Windows starts.

## A few things to know

- The Windows Start menu remains available with the **Windows** key.
- This mod does not turn on Windows' built-in taskbar auto-hide setting.
- The quick reveal is temporary; it does not change your saved preference.
- Disabling or unloading the mod restores the taskbar so you can continue using
  Windows normally.
*/
// ==/WindhawkModReadme==

// ==WindhawkModSettings==
/*
- hotkey: Ctrl+Alt+T
  $name: Hide / show shortcut
  $description: "Press to hide the taskbar or bring it back."
- revealHotkey: Ctrl+Alt+Space
  $name: Quick reveal shortcut
  $description: "Briefly show the taskbar without changing your usual setting."
- startupBehavior: previous
  $name: What should happen at startup?
  $description: "Choose whether to remember your last taskbar state or always start hidden or visible."
  $options:
    - previous: Restore previous visibility state
    - hidden: Always start hidden
    - visible: Always start visible
- revealDurationSeconds: 5
  $name: How long should the taskbar stay visible? (seconds)
  $description: "Choose how long the taskbar stays on screen after a quick reveal (1–60 seconds)."
*/
