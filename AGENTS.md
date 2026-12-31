# wlkr-blood-ui

**Change nothing here.** This moved to [wlkr-si/prism](https://github.com/wlkr-si/prism) under `desktop/` and is archived. On Shane's Mac that is the `prism` folder beside this one. Read `desktop/AGENTS.md` there. What follows is kept as it was.

The window every WLKR.SI Mac app starts from, in Blood. Read [DESIGN.md](DESIGN.md) before you change anything a person sees, and [README.md](README.md) for how an app uses the package and for every command.

- **Values have two homes.** `pkg/wlkr_ui/tokens.blood` is generated from [wlkr/ui](https://github.com/wlkr-si/ui), so never edit it by hand. `pkg/wlkr_ui/native.blood` holds the sizes only a Mac window needs. Nothing else holds a raw number.
- **Every rule names its source.** When you add or change one in DESIGN.md, say whether it came from Prism, Hex, Spaceman or Shane, or mark it "Ours".
- **The package does the work.** `demo/` describes a window and draws one page as an app would. If it needs a control, the package is missing it.
- **Nothing blocks.** What comes from outside the window is a wish in `errands.blood` and arrives as news. Mac-only code stays in `mac/` behind `wlkr_ui.Mac`.
- **Knobs and the check stay out of release builds.** `pkg/wlkr_knobs` and `pkg/wlkr_check` may use `wlkr_ui`, never the other way round.
- **Everything works by command.** A new control gets a name to press and shows in `status` and `shot`, in the same change. A step never copies, opens or closes anything for real. It says what it would have done.
- **Leave the screen alone.** Work offscreen. Only `open` makes a window, and only `--front` brings it forward.
- **Blood is pinned** in `workspace.blood`. Move the pin in a change of its own, and compare pictures from before and after.
- **No comments in code and no test suites.** Prove a change with pictures and command output.
- **This repository is public.** Keep home folder paths and private details out of code, commits and issues. Code borrowed from Anomaly's MIT projects keeps its notice in THIRD_PARTY_NOTICES.md. Copy nothing from a project without a licence.

Before a commit, run `blood check`, `blood lint`, `node tools/check.mjs`, `node tools/tokens.mjs --check` and `tools/corners`.
