# wlkr-blood-ui

**This moved.** It is Prism macOS now, in [wlkr-si/prism](https://github.com/wlkr-si/prism/tree/main/desktop), with its whole history. Start at [wlkr.si/prism/macos](https://wlkr.si/prism/macos).

| Here | There |
| --- | --- |
| `pkg/wlkr_ui`, `wlkr_ui` | `desktop/pkg/prism`, `prism` |
| `pkg/wlkr_knobs`, `wlkr_knobs` | `desktop/pkg/prism_knobs`, `prism_knobs` |
| `pkg/wlkr_check`, `wlkr_check` | `desktop/pkg/prism_check`, `prism_check` |
| `wlkr_ui.Prism` | `prism.Values` |

Nothing here changes any more. What follows is how it was on the day it moved.

The window every WLKR.SI Mac app starts from, in [Blood](https://github.com/anomalyco/blood) and its native UI. A side rail with search and tabs, pages of settings or pages an app draws itself, light and dark, all of it reachable by keyboard and by command.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/window-dark.png">
  <img src="docs/window-light.png" alt="The demo window: a rail with search and five tabs beside a page of settings" width="860">
</picture>

It is an alpha. It needs macOS 15 or later on Apple silicon and Blood 0.0.28, which `blood toolchain install 0.0.28` adds beside any other version.

An app describes its window as data. The drawing, the search, the keyboard order and the commands all read that one description, so nothing can be missing from any of them.

## Use it

In `package.blood`, then `blood pkg lock`:

```blood
Package {
    name: "tiny"
    entry: "tiny.main"
    toolchain: "0.0.28"
    deps: [
        Dep {
            name: "wlkr_ui"
            source: .Git { url: "https://github.com/wlkr-si/wlkr-blood-ui.git", branch: "main", path: "pkg/wlkr_ui" }
            allow_ffi: true
            caps: [.Clock, .Env, .Fs, .Net, .Process, .Stdio]
        }
        Dep { name: "ui", source: .Blood, allow_ffi: true, allow_callbacks: ["blood_ui_live_relayout_cb"] }
    ]
}
```

In `main.blood`:

```blood
namespace tiny

pub struct State { login: bool = true }

fn describe(s: State) -> wlkr_ui.Window {
    wlkr_ui.Window { name: "Tiny", version: "0.0.0-alpha", icon: "icon.png", tabs: [
        wlkr_ui.Tab { key: "general", label: "General", icon: "gearshape", sections: [
            wlkr_ui.Section { rows: [wlkr_ui.Row.switch("login", "Open at login", s.login)] }
        ] }
    ] }
}

fn change(mut s: State, move c: wlkr_ui.Change) {
    if c.key == "login" && c.value is .On(on) { s.login = on }
}

pub fn main() -> u8 {
    provide { ui.WindowHost, wlkr_ui.Mac, std.sys.Host } {
        wlkr_ui.main(State {}, |s| describe(s), |mut s, move c| change(mut s, move c))
    }
}
```

`change` can read and write files or call anything else its `main` provides. End a `match` on what a change holds with `_ => {}`, because later versions add values. An app with commands of its own handles those first and leaves the rest to `wlkr_ui.main`.

The app runs from inside a bundle. Its `Resources` folder holds the three Geist files and `GeistMono-Regular.ttf`, copied from `pkg/wlkr_ui/fonts` here into the app, and the icon as a PNG. [tools/demo](tools/demo) makes one.

The foot of the rail shows the app's icon, name and version over the WLKR.SI name, which the package draws itself.

A row's key is its name for people and agents, so keep it short, plain and unique in the window. A choice is for a few short words. Use a picker for longer ones.

## Draw a page of your own

A tab can hold a page the app draws with `ui.View`. `wlkr_ui.run` takes the place of `wlkr_ui.main` and adds two things: a `draw`, and a list of wishes that `change` may fill.

```blood
namespace tally

pub struct State { count: u64 = 0, system: str = "" }

fn describe(s: State) -> wlkr_ui.Window {
    wlkr_ui.Window { name: "Tally", version: "0.0.0-alpha", icon: "icon.png", waiting: s.system.is_empty(), tabs: [
        wlkr_ui.Tab.own("tally", "Tally", "number", wlkr_ui.Page { parts: [
            wlkr_ui.Part.new("system", "Your macOS").with_also("version")
            wlkr_ui.Part.new("add", "Add one").with_also("count")
        ] })
    ] }
}

fn change(mut s: State, move c: wlkr_ui.Change, mut wishes: Vec<wlkr_ui.Wish>) {
    match c.value {
        .Tab(_) => wishes.push(.Run { tag: "system", program: "/usr/bin/sw_vers", args: ["-productVersion"], within_ms: 5_000 })
        .News(news) => s.system = if news is .Ended { out, .. } { "macOS ${out.trim()}" } else { "Not known" }
        .Pressed => s.count += 1
        _ => {}
    }
}

fn draw(s: State, p: wlkr_ui.Pen, mut v: ui.View<wlkr_ui.Event>) {
    let q = p.theme.prism
    v.col("page", ui.Box { gap: q.space_4 }) { mut v =>
        wlkr_ui.heading(p, "system", s.system, mut v)
        let ink = v.style(wlkr_ui.words(wlkr_ui.REGULAR, q.text_md, p.theme.soft(p.under)))
        v.text("count", "${s.count} so far", ink)
        wlkr_ui.button(p, "add", "Add one", .Primary, true, mut v)
    }
}

pub fn main() -> u8 {
    provide { ui.WindowHost, wlkr_ui.Mac, std.sys.Host } {
        wlkr_ui.run(State {}, |s| describe(s), |mut s, move c, mut wishes| change(mut s, move c, mut wishes), |s, p, mut v| draw(s, p, mut v))
    }
}
```

The package keeps everything around the page: the rail, the header, scrolling, focus, search, the themes and the commands.

- **Parts.** List everything a person can press, type in or land on, in Tab order, and draw it as a node with the same key. Give each key once: of two alike, only the first is reached. From that list come the names for commands, Tab, search by label and other words, and what `status --json` shows. A part with no label stays out of search. `in_group` makes arrows move inside a group that Tab enters once.
- **The pen.** `p.at` is the tab's key, or the key of what is over the page. `p.theme` has the colours and sizes, `p.under` the colour behind, and `p.room` the space there is.
- **Pieces.** `button`, `icon_button`, `field`, `press_row`, `heading`, `paragraph`, `wraps`, `line`, `dot`, `figure`, `trend`, `meter`, `head`, `cell` and `copies` come drawn. [DESIGN.md](DESIGN.md) says when to use which. For a part of your own, send its change with `v.on_click(wlkr_ui.say(key, .Pressed))`, ask `p.lit` whether to draw the ring and `ring` to draw it. `drags` sends where it was dragged. `listens` sends every key, press and wheel turn as it comes, with typed letters always as text.
- **Changes.** They arrive in `change` as they do from settings: `.Pressed`, `.Text`, `.Drag`, `.Input`, `.Closed` when what is over the page should go, and `.Tab` when a tab opens, the first one at the start included.
- **The rest of the window.** `Page { wide: true }` gives a wider column, and `fills: true` the full height with no scrolling. `Window` takes a `size`, an `aside` for the right end of the header (a tab can have its own), a `notice` with up to two actions, one thing `over` the page, under a part or in the middle, and `shortcuts`. ⌘W always closes the window.

### Text to write, text to read and things to set

Some parts hold something. Say what in the description, then draw them by key.

```blood
wlkr_ui.Page { parts: [
    wlkr_ui.Part.editor("rule", "The rule", s.rule).with_hint("What to do, and when").locked(s.saving)
    wlkr_ui.Part.note("note", "Note", s.note).with_hint("Good for anything")
    wlkr_ui.Part.reader("guide", "The guide", s.markdown)
    wlkr_ui.Part.number("cups", "Cups at once", s.cups, 1, 12)
    wlkr_ui.Part.choice("span", "How far back", s.span, [wlkr_ui.Item.new("hour", "1 hour"), wlkr_ui.Item.new("day", "24 hours")])
] }
```

```blood
wlkr_ui.one_of(p, "span", mut v)
wlkr_ui.number(p, "cups", mut v)
wlkr_ui.editor(p, "note", mut v)
v.col("tall", ui.Box { h: .Fixed { pt: tall } }) { mut v => wlkr_ui.editor(p, "rule", mut v) }
wlkr_ui.reader(p, "guide", mut v)
```

| Part | Draw it with | What `change` hears |
|---|---|---|
| `editor` | `editor`, which fills the height it is given | `.Text` with the whole text, on every edit |
| `note` | `editor`, which grows with its words | `.Text`, and `.Pressed` when Return lets go |
| `reader` | `reader`, as tall as its Markdown | `.Pick` with a link's address when it is pressed. Answer with the wish `Open` |
| `number` | `number` | `.Count` with the new number. Its buttons are `KEY.less` and `KEY.more` |
| `choice` | `one_of` or `segmented` | `.Pick` with the option's key. The options are `KEY.OPTION`, as in settings |

- The package keeps the caret, the selection, the scroll and undo for each key, for as long as the key is in the description. Leave the key out once to start afresh with another text, or say whose text it is with `.of_document("kettle")`, and another name starts afresh.
- A key is unique in the whole window, on every tab and in what is over the page. Two editors with one key would share one text.
- Keep the text you are sent and give it back. Trim it when it is saved, not on every `.Text`, or nobody can type a space. Until somebody edits, what you give is where the text starts, so it can arrive late or in pieces and Command Z never takes it away. After that another text, such as someone else's version, takes the old one's place as one undo step. After you give an empty text, the next one starts afresh. Lock an editor while its text is on the way, so nobody types ahead of it.
- A link in a reader is a part named after its words, such as `guide.handbook`. Only http, https and mailto addresses are links. Any other is plain words.
- Words that may need more than one line go through `paragraph`, or `wraps` for a style of your own, never a plain `text_box`. Blood measures a wrapped `text_box` by one rule and macOS draws it by another, so its last words can be cut off without a sign. `wraps` decides the lines itself for the width it gets, so give it `.Fill` or `.Fixed`. VoiceOver, `status`, `shot` and `waitfor:` still have the plain sentence.
- `copies` puts its words on the clipboard by itself, then sends `.Pressed`.
- When you put space around a piece inside a menu or a sheet, draw it with `p.inset(space)`, so its corner and its width know about it.
- Give the box around a part a key of its own. The first node with the part's key is taken for the part.

### Wishes and news

`change` asks for things by adding them to its list.

| Wish | What happens |
|---|---|
| `Send` | One line goes to a Unix socket. News: `.Reply` with all it said, `.Away` or `.Late` |
| `Run` | A program runs. News: `.Ended` with its exit code (below 0 for a signal) and what it wrote, `.Away` if it did not start, or `.Late`, and then it is stopped. It and what it started also stop when the app ends. With `stays: true` it is never stopped: it runs on after `.Late` and after the app, and what it writes from then on is lost |
| `Wake` | News after that long: `.Due`. A new one with the same tag replaces the old one |
| `Folder` | macOS asks for a folder. News: `.Chosen`, with nothing in it if nobody chose |
| `Focus`, `Reveal` | Put focus on a part, or only scroll it into view, as for the line the arrows point at while a person types above the list |
| `Tab`, `Top`, `Back` | Open a tab, scroll to the top, or back to where the page was before `Top` |
| `Copy`, `Open` | Copy text, open a whole path or a web address |
| `Show`, `Close`, `Quit` | Show the window, close it as the red button does, end the app |

News arrives as a change whose key is the wish's tag and whose value is `.News`. Nothing blocks and there are no threads. A late answer still has its tag, so compare it with what you asked for last.

Set `waiting` while the page is not worth looking at yet, and commands wait for it, 10 seconds at most. Leave it off for readings that keep coming.

When a command takes the step, nothing is copied, opened, chosen, closed or quit. The answer lists it under `would`. `Show` does happen, behind the person's work.

## Live in the menu bar

An app can go on after its window closes, with a figure in the menu bar and a menu under it. It uses `wlkr_ui.run` and says so in its description:

```blood
wlkr_ui.Window {
    lives_on: s.keep
    figure: .Some(wlkr_ui.MenuFigure { picture: FIGURE, tip: "3 chores left", menu: [
        wlkr_ui.MenuLine.words("left", "3 chores left")
        wlkr_ui.MenuLine.new("next", "Water the plant")
        wlkr_ui.MenuLine.gap("end")
        wlkr_ui.MenuLine.new("open", "Open Tally")
        wlkr_ui.MenuLine.new("quit", "Quit")
    ] })
    ..
}
```

and in `change`:

```blood
.Menu => wishes.push(.Send { tag: "menu", path: s.socket, line: "chores", within_ms: 1_000 })
.Life(life) => s.seen = life is .Shown | .Focused | .Left
.Pressed => match c.key {
    "open" => wishes.push(.Show)
    "quit" => wishes.push(.Quit)
    _ => {}
}
```

- **The window.** The red button and ⌘W hide it and take the Dock icon away. ⌘Q and `Quit` end the app. To leave a program running as the app ends, wish for `Run` with `stays: true` and then `Quit`. Opening the app again in Finder, Spotlight or the Dock brings it back. If `lives_on` turns false while the window is hidden, the app ends.
- **The figure.** `picture` is an SVG in a square, drawn at 1x and 2x. Only how solid each part is counts, because macOS picks the colour. `tip` is its tooltip and what VoiceOver reads. Give `.None` and it goes.
- **The menu.** `MenuLine.new` can be pressed, `words` only says something and `gap` is a line between groups. A press arrives as `.Pressed` with the line's key. As someone opens the menu the app hears `.Menu`. What it asks for then has 0.3 seconds to arrive, and after that the menu opens with the lines it has.
- **Who is looking.** `.Life` says `Shown`, `Hidden`, `Focused` or `Left`. Ask often only while the window is shown. The first `.Tab` comes even when the app starts with no window. A covered or minimised window still counts as shown.
- **At login.** Give the login item the one argument `--quiet`. The app then starts with no window, no Dock icon and nothing brought forward. If it is running already, the second one ends.
- **Info.plist** needs `LSUIElement` set to true. Without it the Dock icon shows for a moment at login. The package puts the icon in the Dock whenever the window shows.
- **Its address.** Set `door` to a whole path to listen there, instead of at the address the package works out. The folder must be one only you can open, and is made if its parent is there. An app that reads the path from the environment names those variables in `env`, so that `open` hands them on. There is one running copy for each address. The path can have about 100 bytes.
- **When it does not start.** An app that names its `door` and cannot listen there ends, with no window and no figure. A folder that is not private or a path that is too long is refused by every command, with the code `no_door`. Whatever else stops a start is kept in a file beside the address, `window.sock.why` for `window.sock`, until a start succeeds. `open` and `status --live` read it out, so at login nothing is lost: ask `status --live --json` why there is no figure.

An agent reads and presses the menu without opening it:

```sh
Tally open --quiet                    # start it with no window
Tally status --live --json            # open, running, and the figure with its menu, asked for afresh
Tally status --live press:figure.next # press a line by its key
Tally shot figure.png --figure        # the picture in the menu bar
Tally close                           # hide the window
Tally quit                            # end it
```

## The demo

[demo/main.blood](demo/main.blood) is the example to copy, and [demo/chores.blood](demo/chores.blood) for a page of its own. The first run builds it.

```sh
tools/demo open                                       # the real window, behind your work
tools/demo open --front                               # the same, brought forward
tools/demo close                                      # or quit, which also ends an app that lives in the menu bar
tools/demo shot out.png press:tab.labs                # a picture, and the screen as text
tools/demo shot out.png --size 1200x900 system:dark
tools/demo status --json key:cmd+k type:theme         # what is going on
tools/demo status set:appearance=dark press:login
tools/demo shot chores.png press:tab.chores press:add type:"Water the plant" key:return
tools/demo status --live waitfor:"9 times"            # until the words are on the page
tools/demo help                                       # every step, name and exit code
```

`press:`, `move:` and `slide:` take a key or the words on the thing, such as `press:Save` or `move:"Add a chore"`. A key always wins. Capitals do not matter, all the words come before a start that ends with a whole word, and the window looks at the moment it takes the step. When several fit, the refusal is `several` and names their keys.

`type:` writes a line break or a tab into an editor. In a note, a one-line field and anywhere else they are the Return and Tab keys, and what follows goes wherever the focus then is. If that takes no text, the command is refused and names what was left. A locked editor refuses too.

`waitfor:WORDS` waits until those words are on the page, scrolled into view or not. Each one has 30 seconds of its own, and the refusal names the words that did not come. With a menu, search or sheet open it looks only in there. `slide:NAME=X,Y` drags a part of an app's own page that many points. `folder:PATH` answers an app that asks for a folder.

Only `open` opens a window. Everything else draws offscreen, starts fresh each time and saves nothing but the picture. With `--json`, stdout holds JSON alone. Words always go to stderr.

## The open window

`--live` sends the same command to the window that is open, with the same steps and the same answer. The steps reach the window as input of its own, so the pointer, the keyboard and whatever is in front stay as they are.

```sh
tools/demo status --live                              # the window as it is now
tools/demo shot now.png --live press:tab.labs
tools/demo status --live press:name type:Page size:900x700
```

To keep one session across commands without a window, open it offscreen, leave it in the background and wait for the line that says the session is open. A command sent before that line may find nothing to talk to. The session ends on `close`, or on `quit` for an app that lives on.

```sh
tools/demo open --offscreen &                         # wait for "An offscreen session is open"
tools/demo status --live press:tab.labs
tools/demo shot --live                                # still on Labs
tools/demo close
```

- A command answers once the window has settled, and every wait has a limit.
- The pointer goes back to where the person left it after each command, so a hover from `move:` lasts as long as the command that made it.
- A press that a step holds ends with its command. If the command is refused, runs out of time or loses its caller, the press is cancelled and the value goes back, unless a later step had already ended the press.
- `system:` does not work with `--live`. An open window follows the Mac, and an offscreen session takes the Mac to be light.
- `status --json` says in `open` whether the window is shown and in `running` whether the app is. Both speak of the copy that answers, so without `--live` both are false. A hidden window takes the same steps, and `shot` shows how it would look.
- While someone has the menu in the menu bar open, commands wait until it closes.
- The command you run saves the picture, so the window never writes to your folders.
- An app that is not running answers `not_running` with exit code 5. While someone is in the middle of a press or a drag, the window still answers readings and refuses steps, `close` and `quit` as `busy`. It also answers `busy` with too many commands waiting. A window older than the app on disk can still be read, and refuses steps as `outdated`.
- Each copy of an app listens at its own address, worked out from where it is on disk. The address is a socket in a folder only you can open, in your user cache folder. `open --json` prints it.

## Knobs

A panel beside the window that changes the design tokens while it runs. It is a program of its own, so the release app has none of it.

```sh
tools/knobs open --front                              # the demo with the panel
tools/knobs shot out.png drag:space_2=60              # drag a token's row, then a picture
tools/knobs shot out.png system:dark knob:radius_xl=14
tools/knobs tokens --json pick:login knob:duration_fast=300ms
```

- Drag anywhere on a number or a colour. A colour or a curve opens when you press it, and a curve's four numbers drag. Right click puts one token back.
- The target picks a part of the window and lists only the tokens it uses.
- Copy gives the changed tokens as text for `tokens.ts` or `native.blood`. A Prism token belongs to [wlkr/ui](https://github.com/wlkr-si/ui), so its change is a proposal.
- Control Option Command K hides and shows the panel.

An app gets the panel from a second `main` that calls `wlkr_knobs.main` where the first calls `wlkr_ui.main`, or `wlkr_knobs.run` for `wlkr_ui.run`. See [demo/knobs.blood](demo/knobs.blood).

## Check the window

```sh
tools/corners            # every state of the demo, offscreen
tools/corners --json
tools/corners --split    # the same, shared between four processes
```

The demo here carries two more pages, Parts and Write, with every piece an app can draw. The release demo has neither. The knobs build has them too.

It draws each tab, row, menu and search, hovered, focused and typed into, small and large, light and dark, with the knobs open and with changed tokens. Then it reads what was laid out and names:

- a corner that does not nest, with the shape around it, both corners, the gap, the value it should have and the steps to see it
- anything that takes a press and has no name, because agents press by name
- any part in the description with nothing drawn behind it
- any name that two things have, at once or on two tabs

It exits 0 when there is nothing to name and 1 when there is. An app gets the same check from a second `main` that calls `wlkr_check.main` with a fresh state, `describe` and `change`, or `wlkr_check.run` with `draw` as well. See [demo/corners.blood](demo/corners.blood). Like the knobs, it is not in the release app. It runs `change` for real, so give it providers that write somewhere you can throw away. `--split` runs four of it at once, so use it when they would not write to the same place.

## Look after it

How it should look, and why, is in [DESIGN.md](DESIGN.md).

```sh
node tools/tokens.mjs    # regenerate pkg/wlkr_ui/tokens.blood from Prism, with wlkr/ui checked out in ../ui
node tools/check.mjs     # no raw colours, sizes or timings in the code
node tools/check.mjs ../my-app/window                    # the same for an app's own files or folders
blood check && blood lint
tools/corners            # corners nest, every press has a name and every name is drawn
demo/icon/make.sh        # icon.png and icon.icns from icon.svg
```

The Blood version is pinned in `workspace.blood`.

## Not here yet

- The editor has no spell check and no scroll bar, and nobody has typed into it with an input method on a real Mac.
- Right-to-left text is drawn and wraps, in the editor and the reader, but it starts from the left edge and a line that mixes styles keeps their order from the left. A word longer than its line, in any direction, can pass the edge by a few points.
- A table in the reader that is wider than the page even with its columns squeezed is cut at the page's edge.
- The reader leaves pictures out and shows their description.
- A trend is a picture with a label. Nobody can point at one reading yet.
- One thing at a time can be over the page, and a menu inside a sheet is not possible.
- The page scrolls without a scroll bar, and long text in a field is cut without an ellipsis.
- Bundles from `tools/demo` are signed for the Mac that built them. Signing for other people, updates and releases are up to the app.
- The figure's menu opens on a click, not when the pointer slides over from the menu beside it, and it has no ticks, pictures or menus within it.
- VoiceOver has labels to read, but nobody has tried the window with it.

Found something wrong? [Open an issue](https://github.com/wlkr-si/wlkr-blood-ui/issues).

## Borrowed

The structure and the keyboard manners follow Anomaly's Hex and Spaceman. The knobs panel follows the behaviour of Anomaly's rune-knobs, with none of its code. The look is Prism, the WLKR.SI design system. Type is Geist. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

MIT, see [LICENSE](LICENSE).
