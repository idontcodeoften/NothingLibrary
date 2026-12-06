# Dotframe UI

A Roblox UI library styled after Nothing OS (black and white, dot-matrix titles, one red accent) and iOS (rounded rows, pill switches, springy motion, translucent "glass" windows).

It is used the same way as Rayfield: same function names, same option names, same `Flags` table, and config files in the same format.

## Files

| File | What it is |
| --- | --- |
| `Dotframe.lua` | The whole library in one file. |
| `Example.client.lua` | A LocalScript using every feature: a Player tab built as a tile grid, a crowded Performance tab, the Configs and Appearance tabs, and four widgets. |
| `DotframeNowPlaying.ps1`, `Start-NowPlaying.bat` | The Windows helper for the music player's **This PC** source. Dotframe writes these into your workspace itself, so the repo copies are only for reading or running by hand. |

## Install

**With loadstring (like Rayfield):**

```lua
local Dotframe = loadstring(game:HttpGet("https://raw.githubusercontent.com/idontcodeoften/NothingLibrary/refs/heads/main/DotFrame"))()
```

This needs `game:HttpGet` and `loadstring`. A normal Roblox LocalScript has neither: `HttpGet` is blocked and `loadstring` only works on the server when `LoadStringEnabled` is on.

**As a ModuleScript:** put `Dotframe.lua` in ReplicatedStorage as a ModuleScript named `Dotframe`, then:

```lua
local Dotframe = require(game.ReplicatedStorage.Dotframe)
```

`Example.client.lua` uses the loadstring line.

## Usage (Rayfield style)

```lua
local Dotframe = require(game.ReplicatedStorage.Dotframe)

local Window = Dotframe:CreateWindow({
	Name = "My Game",
	LoadingTitle = "MY GAME",
	LoadingSubtitle = "v1.0",
	Theme = "Glass",                 -- Glass, Dark, Light, Mono, or a table
	ToggleUIKeybind = "RightShift",
	ConfigurationSaving = {
		Enabled = true,
		FolderName = "MyGame",
		FileName = "Settings",
	},
})

local Tab = Window:CreateTab("Player", "user") -- icon: Lucide name or asset id, or leave it out for a dot-matrix letter
Tab:CreateSection("Movement")

local Toggle = Tab:CreateToggle({
	Name = "Sprint", CurrentValue = false, Flag = "Sprint",
	Callback = function(on) end,
})

Tab:CreateSlider({
	Name = "Walk speed", Range = {8, 30}, Increment = 2, Suffix = "studs/s",
	CurrentValue = 16, Flag = "WalkSpeed",
	Callback = function(value) end,
})

Dotframe:LoadConfiguration() -- after all elements exist, like Rayfield
```

## Elements

Every element returns its own settings table with methods added, as Rayfield does. That means `Flags.WalkSpeed.CurrentValue` works.

| Call | Main fields | Methods |
| --- | --- | --- |
| `Tab:CreateSection(name)` | – | `:Set(name)`. Click the header to fold its rows. |
| `Tab:CreateDivider()` | – | `:Set(visible)` |
| `Tab:CreateLabel(text, icon, color, ignoreTheme)` | – | `:Set(text, icon, color)`, `:CreateSettings()` |
| `Tab:CreateParagraph({Title, Content})` | – | `:Set({Title, Content})` |
| `Tab:CreateButton({Name, Callback, Settings})` | – | `:Set(name)`, `:CreateSettings()` |
| `Tab:CreateToggle({Name, CurrentValue, Flag, Callback, Settings})` | `CurrentValue` | `:Set(bool)`, `:Pin()`, `:CreateSettings()` |
| `Tab:CreateSlider({Name, Range, Increment, Suffix, CurrentValue, Flag, Callback})` | `CurrentValue` | `:Set(number)` |
| `Tab:CreateInput({Name, CurrentValue, PlaceholderText, RemoveTextAfterFocusLost, Flag, Callback})` | `CurrentValue` | `:Set(text)` |
| `Tab:CreateDropdown({Name, Options, CurrentOption, MultipleOptions, Flag, Callback})` | `CurrentOption` (table) | `:Set(table)`, `:Refresh(options)`, `:Open()`, `:Close()` |
| `Tab:CreateExpander({Name, Description, Icon, Open})` | – | returns a drawer: see below |
| `Tab:CreateMusicPlayer({...})` | `CurrentValue` (volume) | see [Music player](#music-player) |
| `Tab:CreateKeybind({Name, CurrentKeybind, HoldToInteract, Flag, Callback})` | `CurrentKeybind` | `:Set(key)`, `:Pin()` |
| `Tab:CreateColorPicker({Name, Color, Flag, Callback})` | `Color` | `:Set(Color3)` |

All elements also have `:SetVisible(bool)` and `:Destroy()`.

**Dropdowns** open with a smooth height animation and a turning chevron. The options slide in one by one, and a check mark pops in on the picked ones. With 8 or more options a search box appears at the top. Picking several shows a "3 SELECTED" chip.

**Sections** fold with a turning chevron, and their rows pop back in one after another when unfolded.

## Advanced settings (drawers)

A drawer is a group of rows that folds out under another row. It takes the same `Create*` calls as a tab, including columns and tiles, and drawers can nest.

```lua
-- A row of its own that opens a drawer
local Advanced = Tab:CreateExpander({ Name = "Advanced settings", Description = "More options", Icon = "settings-2" })
Advanced:CreateSlider({ Name = "Smoothing", Range = { 0, 1 }, Increment = 0.05, CurrentValue = 0.4, Flag = "Smooth", Callback = print })

-- Settings under a toggle (a chevron appears on its row)
Tab:CreateToggle({ Name = "Aim assist", Flag = "Aim", Callback = print, Settings = function(More)
	More:CreateDropdown({ Name = "Aim part", Options = { "Head", "Torso" }, CurrentOption = { "Head" }, Flag = "AimPart", Callback = print })
end })

-- Or afterwards, on a toggle, button or label
local More = MyButton:CreateSettings({ Open = false })
More:CreateInput({ Name = "Offset", Callback = print })
```

Drawers have `:Open()`, `:Close()`, `:Toggle()` and `:IsOpen()`. Search looks inside closed drawers and opens the ones that match. Flags inside drawers save like any other.

## Music player

The quickest way is the built-in tab. It has the player, the floating widget switch, Spotify login, lyrics search and an "add a song" row:

```lua
local MusicTab, Music = Window:CreateMusicTab("Music", "volume-2", { Widget = true, Tracks = { ... } })
```

Or put just the player in any tab:

```lua
local Music = Tab:CreateMusicPlayer({
	Name = "Radio",
	Volume = 0.5,
	Flag = "MusicVolume",        -- saves the volume
	ShowLyrics = true,
	LyricsPosition = "Bottom",   -- Bottom · Center · Top
	LyricsMode = "Screen",       -- Screen · World (3D, in front of your camera) · Both
	LyricsDistance = 10,         -- 3D: studs in front of the camera
	LyricsHeight = -1.5,         -- 3D: studs up (+) or down (-)
	LyricsLit = false,           -- 3D: true lets the game's lighting shade the text
	LyricsOffset = 0,            -- seconds, if the lyrics run early or late
	Loop = "All",                -- All · One · Off
	Shuffle = false,
	Autoplay = false,
	Widget = true,               -- also show the floating widget (or a table: { Position, Expanded })
	Tracks = {
		{ Name = "Song", Artist = "Artist", Id = 1234567890, Cover = "rbxassetid://...", Lyrics = "[00:05.00]First line\n[00:09.20]Second line" },
		{ Name = "Real song title", Artist = "Real artist", Id = "Dotframe/Music/song.mp3", Lyrics = "auto" },
	},
	Callback = function(track, index) end,
})
```

- **Audio:** `Id` is a Roblox audio id, or an audio file in your executor's workspace folder (played through `getcustomasset`). Roblox only plays audio the game is allowed to use, so many uploaded ids stay silent. Local files avoid that.
- **The card:** cover art that shrinks a little while paused, title and artist that slide in on each change, a seek bar you can drag, shuffle, previous, play/pause, next, repeat (all, one, off), a lyrics switch, and volume. The controls are dot-matrix icons, so they need no image assets. On narrow rows the extra buttons hide.
- **Visualizer:** a strip of dot columns along the bottom that rises with the music. Roblox only reports overall loudness (not frequencies), so the columns follow the loudness with some movement added.
- **Lyrics on screen:** they stay up even when the menu is closed. The line being sung sits in the middle with the last line above and the next below. Lines slide up as the song goes on, and a bright sweep runs across the current line. Gaps show `• • •`. A "now playing" chip with small level bars sits on top. While paused, the lyrics dim.
- **3D lyrics:** set `LyricsMode = "World"` (or **Lyrics show** in the Music tab) and the lyrics float in the world in front of your camera, on a see-through panel that glides after the camera as you turn. The panel has no collisions: it can't be touched, walked into or hit by raycasts, and it's only in the workspace while lyrics show. Things in the world can block it, like any 3D object. `"Both"` shows the screen and 3D lyrics together. `Music:PinLyrics(true)` leaves the panel where it is so you can walk around it; `Music:SetLyricsDistance(studs, height)` moves it closer or further.
- **Lyrics formats:** LRC (`[mm:ss.xx] text`, several stamps per line work, word stamps are ignored), or plain text (one line each, spread over the song). `Lyrics = "auto"` finds synced lyrics on lrclib.net using `Name` and `Artist` (and the song length when known, to pick the right version). It tries the exact title and artist, then a looser search, and skips results whose title doesn't match. If nothing is found you see "No lyrics found" for a few seconds and a notification pointing to **Find lyrics**. Set `LyricsNotify = false` to turn the notification off.
- **If audio won't load:** after 4 seconds you get a notification. If the song has lyrics, they play on a timer so you can still preview them. If the audio loads later, the lyrics switch back to following it.
- **Methods:** `:Play(index)`, `:Pause()`, `:Toggle()`, `:Stop()`, `:Next()`, `:Previous()`, `:Seek(seconds)`, `:SetVolume(0–1)`, `:SetShuffle(bool)`, `:SetLoop("All"|"One"|"Off")`, `:SetLyricsVisible(bool)`, `:SetLyrics(text, index)`, `:AddTrack(track)`, `:SetTracks(list)`, `:GetTrack()`, `:GetTime()`, `:GetNowPlaying()` (`{ Name, Artist, Duration, Source }` from any source), `:UseLyrics(text)` (use these lyrics for the song playing now, from any source), `:ForgetLyrics()`, `:SetLyricsMode(mode)`, `:PinLyrics(bool)`, `:SetLyricsDistance(studs, height)`, `:GetPcApps()`, `:SetPcFollow(app)`. `.TrackChanged` is a signal and `.Sound` is the Sound. `Dotframe:ParseLyrics(text)` returns the parsed lines.
- **Floating widget:** `Music:ShowWidget()` (or `Music:Pin()`), `Music:HideWidget()`. It's a "now playing" card you drag by its grip, separate from the menu, so it stays up when the menu is closed. Folded, it shows the cover, song, artist, progress, a play button and an arrow. Tap the arrow (or the cover) to unfold the full controls and visualizer. The controls hide fully while folded, and on narrow widths the volume bar, then the volume button, then shuffle and repeat drop out so nothing overlaps. Its position and folded state save with the config. The tab card and the widget always show the same thing.
- **Performance:** the update loop only runs while something plays, at 30 times a second. A view only updates while it's on screen: the card when its tab is open, the widget when it's shown. A visualizer dot only changes when its level changes.

### Where the music comes from

`Music:SetSource(...)`, or **Play from** in the Music tab:

| Source | What plays | Lyrics |
| --- | --- | --- |
| `"Songs"` | Your `Tracks` (Roblox audio ids or local files) inside Roblox | From each track's `Lyrics` |
| `"PC"` | Whatever Windows is playing: Spotify, SoundCloud or YouTube in a browser, most apps. Needs the helper below. | Fetched from lrclib.net, timed to the app |
| `"Spotify"` | Whatever you play in Spotify on your PC or phone. Roblox can't play Spotify's audio, so the sound comes from Spotify. | Fetched from lrclib.net for each song, timed to Spotify |
| `"Lyrics"` | Nothing, just a timer | The lyrics you picked in **Find lyrics**, when nothing else is playing |

With every source, lyrics are found by themselves when the song changes. If they're wrong or missing, use **Find lyrics** (below).

### This PC (Windows helper, no account needed)

A small PowerShell script reads what Windows is playing. That's the same info as the media pop-up you get from the volume keys. It passes it to Dotframe through files in your executor's workspace.

1. In the Music tab, open **Use music from this PC** and press **Set up**. Dotframe writes `DotframeNowPlaying.ps1` and `Start-NowPlaying.bat` into `workspace/Dotframe/NowPlaying/`.
2. Open that folder (most executors have an "open workspace" button) and double-click **Start-NowPlaying.bat**. Keep its window open.
3. Set **Play from** to **This PC** and play music in any app.

What you get:
- **Song info:** title, artist and cover, and lyrics from lrclib.net, timed to the app's real position.
- **Buttons:** play/pause, next, previous, seek, shuffle and repeat control the app. Volume only changes Dotframe's own songs.
- **YouTube tidy-up:** titles like "Artist - Song (Official Video)" are cleaned up before the lyrics search. "VEVO" and " - Topic" are removed from channel names.

Notes:
- **Windows 10 (1809+) or 11 only.** The helper uses Windows PowerShell 5.1, which every Windows PC has. If started from PowerShell 7 it restarts itself in 5.1.
- **Spotify not detected?** In the Spotify desktop app, open Settings, then Display, and turn on **Show desktop overlay when using media keys**. Without it Spotify doesn't tell Windows what's playing, so the helper can't see it.
- **Several apps playing:** the helper follows whatever is playing. To always follow one app (for example Spotify while YouTube is open), open **Use music from this PC**, press **Find apps playing music** and pick it under **Follow app**. The helper's window also lists the apps it can see. In code: `Music:GetPcApps()`, `Music:SetPcFollow("spotify")`, `Music:SetPcFollow("auto")`.
- **Apps that don't share the position:** some apps (often browsers) don't share how far into the song you are. Then the lyrics start when the song changes, and **Lyrics timing** fixes drift.
- **Blocked file types:** some executors won't write `.bat` or `.ps1` files. Dotframe then saves them with `.txt` added and tells you to remove it.
- **What the helper touches:** it only reads and writes files in its own folder: `nowplaying.json`, `command.txt`, `follow.txt` and cover images. It sends nothing over the internet.
- **Copies:** `DotframeNowPlaying.ps1` and `Start-NowPlaying.bat` are also in this repo. To run them from somewhere else, add `-Folder "<workspace>\Dotframe\NowPlaying"`.
- **In code:** `Music:SetSource("PC")`, `Dotframe:InstallNowPlayingHelper()`.

### Spotify

Dotframe reads what you're playing through Spotify's official Web API, every 2 seconds, and counts smoothly in between. Skips and seeks in Spotify show up within about 2 seconds.

- **Needs Spotify Premium:** since February 2026, Spotify developer apps only work when the account that made the app has Premium. Without it, the dashboard won't let you tick **Web API**, and the Spotify source can't be used. Use **This PC** instead: it reads Spotify through Windows with no account needed, and lyrics are found for each song by themselves.
- **With Premium:** you get song info, cover, timing and lyrics, and the buttons on the card and widget control Spotify: play/pause, next, previous, seek, shuffle, repeat and volume.
- **Other Spotify limits:** one development app per developer account, and up to 5 users added to the app. Spotify can also block an action (for example, with no device active); the buttons then dim after the first refusal.
- **Setup, once** (the Music tab walks you through it):
  1. Create an app at developer.spotify.com/dashboard. Tick **Web API**, and add the Redirect URI `http://127.0.0.1:8888/callback`.
  2. Paste its Client ID and Client Secret, press **Copy login link** and open the link in your browser.
  3. After you agree, the browser lands on a page that won't load. That's expected: copy its address, paste it in, and press **Connect**.
- **Where the login is kept:** `Dotframe/Spotify.json` in your executor's workspace. It's never put in config files. Anyone with that file can control your Spotify, so don't share it. **Disconnect** deletes it.
- **Needs:** your executor's `request` function (for logging in and the Spotify API) and `HttpGet` (lyrics, cover art). Cover art is saved to `Dotframe/Cache` and shown through `getcustomasset`.
- **In code:** `Dotframe.Spotify.IsConnected()`, `.Connect(clientId, clientSecret, addressOrCode)`, `.Forget()`, `.Api(method, path)`.

### Find lyrics (wrong or missing lyrics, any app)

Lyrics are found by themselves for every source. When they're wrong or missing:
1. Press **Search playing song**. It fills in the song that's playing now and searches lrclib.net. Or type a name and press **Search**.
2. Tap a result. It's used straight away for the song playing now, stays in sync with it, and is remembered for that song until you close the game. **Find again** goes back to the automatic lyrics.
3. If nothing is playing (for example a SoundCloud tab without the PC helper), press **Start on a timer** when the song starts. **Lyrics timing** (Earlier / Later) fixes drift.

From code: `Dotframe:SearchLyrics(query)` returns `{ Name, Artist, Duration, Lyrics, Synced }` results, then `Music:UseLyrics(result.Lyrics)`. `Music:ShowLyrics(text, { Name, Artist, Duration })` always starts a timer. Also `Music:NudgeLyrics(seconds)` and `Music:SetLyricsOffset(seconds)`.

## Columns

`Tab:CreateColumns(...)` puts rows side by side. It returns one object per column, and each column takes the same `Create*` calls as a tab: buttons, toggles, sliders, sections, even tiles.

```lua
local Left, Right = Tab:CreateColumns(2)          -- 2 to 4 equal columns
Left:CreateButton({ Name = "Save", Callback = save })
Right:CreateButton({ Name = "Load", Callback = load })

local Wide, Narrow = Tab:CreateColumns({ 2, 1 })   -- widths 2:1
```

- **Search and sections:** search filters rows inside columns, and a section above the columns folds them too.
- **Narrow windows:** columns stack on top of each other when each would be under 170 px wide, e.g. on phones.

## Tiles

Tiles are the square, bento-style elements from the first mockup. Give an element a `Style`, or use one of the two tile calls, and it becomes a tile. Tiles made one after another share a grid of 4 columns (2 on narrow screens). A normal row, section or divider afterwards starts a new block below. Every tile takes `Span = {columns, rows}` to change its size.

| Call | Default size | What it looks like |
| --- | --- | --- |
| `Tab:CreateSlider({..., Style = "DotColumns"})` | 2×2 | A big dot-matrix number over 12 columns of dots. Drag across the tile to change it. |
| `Tab:CreateSlider({..., Style = "Dial"})` | 1×1 | A ring of dots with the number in the middle. Drag around the ring. |
| `Tab:CreateToggle({..., Style = "Tile"})` | 1×1 | The whole tile lights up when on. `Icon` takes an asset id; without one, the first letter is used. |
| `Tab:CreateButton({..., Style = "Hold", HoldTime = 1})` | 1×1 | Fills up while held and runs the callback when full. Letting go early cancels it. |
| `Tab:CreateKeybindTile({Name, Keybinds = {...}})` | 2×1, 2×2 for 3+ binds | Several keybinds in one tile. Each entry takes the same settings as `CreateKeybind`. It is returned in `.Keybinds` and works like any keybind (`Flag`, `:Set`, `:Pin`, click its key to rebind). |
| `Tab:CreateStat({Name, Value, Suffix, Interval, Decimals, Max, Style})` | 1×1 | A live number. `Value` is a function called every `Interval` seconds (default 1). Bars show the last 12 values; `Style = "Number"` hides them. `:Set(number)` pushes a value by hand. |

Slider, toggle, button and keybind tiles keep the same fields, flags and methods as their row versions.

```lua
local Binds = Tab:CreateKeybindTile({
	Name = "Keybinds",
	Keybinds = {
		{ Name = "Dash", CurrentKeybind = "Q", Flag = "DashKey", Callback = function() end },
		{ Name = "Sprint", CurrentKeybind = "LeftShift", HoldToInteract = true, Flag = "SprintKey", Callback = function(holding) end },
	},
})
local Dash = Binds.Keybinds[1]

Tab:CreateStat({ Name = "Ping", Suffix = "ms", Value = function()
	return game.Players.LocalPlayer:GetNetworkPing() * 1000
end })
```

The keybind callback works as in Rayfield. A normal bind calls `Callback()` on press. A bind with `HoldToInteract = true` calls `Callback(true)` on press and `Callback(false)` on release. Keys pressed while typing in chat or a text box are ignored. To rebind, click the key: it blinks `PRESS...`, then press the new key, or Escape to cancel.

## Key system

Same settings as Rayfield. The key screen shows before anything else is built, and `CreateWindow` waits until a good key is entered. If the player closes it, the script stops there.

```lua
local Window = Dotframe:CreateWindow({
	Name = "My Hub",
	KeySystem = true,
	KeySettings = {
		Title = "My Hub",
		Subtitle = "Key system",
		Note = "Get the key from our Discord",
		FileName = "MyHubKey",       -- Dotframe/Key System/MyHubKey.rfld
		SaveKey = true,              -- skip the screen next time if the key still works
		GrabKeyFromSite = false,     -- true: each Key entry is a URL whose body is the key
		Key = { "hello" },
		-- Dotframe extras:
		Link = "https://example.com/key", -- "Get key" button copies it
		MaxAttempts = 5,
		Validate = function(key) return key == "hello" end, -- your own check (runs before Key)
	},
})
```

A wrong key shakes the card and turns the field red. A good key opens the lock, then the window plays its intro. Notifications sent while the key screen is up are dropped.

## Animations

Animations are smooth by default (quick ease-out, no overshoot). Set `Bouncy = true` in `CreateWindow`, call `Window:SetBouncy(true)`, or use **Bouncy animations** in the Appearance tab for the springy style. **Reduce motion** turns most of them off.

## Library functions

| Call | Notes |
| --- | --- |
| `Dotframe:Notify({Title, Content, Duration, Image})` | Grows from a dot at the top of the screen. A short message fits in one pill; a longer one opens into a card that shows the whole text. Without `Duration`, longer messages stay up longer (4–12 s). Click it to dismiss. |
| `Dotframe:LoadConfiguration()` / `Dotframe:SaveConfiguration()` | Saving is automatic when `ConfigurationSaving.Enabled`. Several quick changes are written in one save. |
| `Dotframe:SetVisibility(bool)`, `Dotframe:IsVisible()` | |
| `Dotframe:Destroy()` | Removes all UI, connections and flags. |
| `Window.ModifyTheme("Dark")` or `Window:ModifyTheme(table)` | Both the dot and colon forms work. |
| `Window:SetAccent(Color3)`, `Window:SetTransparency(0–0.95)`, `Window:SetScale(0.6–1.5)`, `Window:SetReduceMotion(bool)` | |
| `Dotframe.Flags` | `Flag` → element |

## Background, blur, effects and logo

All of these can be set in `CreateWindow`, changed later from code, or picked by players in the Appearance tab. The Appearance tab saves them with the rest of the config.

```lua
local Window = Dotframe:CreateWindow({
	Name = "My Game",
	Blur = true,                -- blur what's behind the window; default on
	BlurStrength = 1,           -- 0 to 1
	Effect = { Name = "Snow", Amount = 40, Color = Color3.new(1, 1, 1) },
	Background = { Image = "rbxassetid://123456", Dim = 0.35, Transparency = 0, ScaleType = "Crop" },
	Logo = "zap",               -- replaces the letter in the top-left square
	CornerRadius = 24,
	SidebarHover = true,        -- false: the sidebar stays as icons
})
```

| Call | Notes |
| --- | --- |
| `Window:SetBackground(image, {Transparency, Dim, ScaleType})` | `image` can be an asset id, an `"rbxassetid://..."` string, or a file path such as `"Dotframe/background.png"`. File paths need `getcustomasset`. `Dim` darkens the picture so text stays readable. `ScaleType` is `Crop`, `Fit`, `Stretch` or `Tile`. Pass `nil` as the image to change only the options, or `""` to remove the picture. |
| `Window:SetBlur(on, strength)` | Blurs only the part of the game behind the window, like frosted glass. It uses the same method as Fluent's acrylic: an almost invisible glass pane in front of the camera, matched to the window, plus a depth-of-field effect. The game's own depth-of-field effects are paused while the blur is on. It only updates when the camera or window moves, and switches off while the menu is hidden. **For it to show:** graphics quality must be set to Manual and 8 or higher (players on Automatic or lower get a one-time notice). FPS boosters that switch parts to SmoothPlastic or turn off depth of field skip Dotframe's own parts, and Dotframe puts them back if anything changes them, and the window must be see-through (`Transparency` around 0.4 or more; Glass defaults to 0.42). |
| `Window:SetEffect(name, {Amount, Color})` | Draws `Rain`, `Snow`, `Stars`, `Fireflies` or `Dust` behind the window's content, or `None`. Each particle is a looping tween, so Lua does no work per frame. They pause while the menu is hidden or Reduce motion is on. `Dotframe.Effects` lists the names. |
| `Window:SetLogo(source, {Fill, Tint})` | Takes an icon name, asset id or file path. Icon names are tinted to match the theme. Pictures fill the logo square in their own colours. `nil` brings back the letter. |
| `Window:SetCornerRadius(px)`, `Window:SetSidebarHover(bool)` | |

**Uploading your own background:**
- **Upload it to Roblox:** use Create → Decal. Use the image's asset id, which can differ from the decal's id.
- **Use a local file:** put it in your executor's workspace folder and type its path, e.g. `Dotframe/background.png`.

## Phones and tablets

- **Window size:** on small screens the window gets smaller instead of zooming out, so text stays full size. It only zooms out on screens smaller than 340×280.
- **Narrow windows:** the tab title uses smaller dots. Search becomes an icon that opens over the title when tapped.
- **Tiles:** the grid drops to 2 columns.
- **Notifications:** they fit the screen width.
- **Sidebar:** tap the logo to open or close it.
- **Reopening:** a draggable button reopens the menu after it's hidden.

## Mobile buttons

Phones have no keyboard, so keybinds need on-screen buttons. There are two ways to make them.

**In code:**

```lua
Dotframe:CreateMobileButton({ Target = DashKeybind, Name = "Dash" })                 -- any keybind, toggle or button element
Dotframe:CreateMobileButton({ Target = "AutoJump", Icon = "arrow-big-up" })          -- or its Flag
Dotframe:CreateMobileButton({ Name = "Shoot", HoldToInteract = true, Callback = function(down) end, Position = UDim2.fromScale(0.8, 0.6) })
```

**Made by players:** add `Window:CreateMobileTab("Mobile")`. In that tab, players can:
- Choose any keybind, toggle or button from your menu and add a button for it.
- Change each button on its own. Under **Your buttons**, every button folds out its own settings:
  - **Move it:** only that button wobbles and can be dragged. The others keep working, and a "tap to finish" pill ends it.
  - **Size, opacity and text.**
  - **Lock:** it can't be dragged.
  - **Hide.**
  - **Remove.**
- Use **Move all buttons** to drag any of them in one go (each still moves on its own), set the size and opacity new buttons start with, or hide all buttons.

From code each button has `:SetSize(px)`, `:SetOpacity(0–1)`, `:SetLocked(bool)`, `:SetHidden(bool)`, `:SetLabel(text)` and `:Edit(bool)`. `CreateMobileButton` also takes `Size`, `Opacity`, `Locked` and `Hidden`.

What each button does:
- **Keybind:** fires like a key press. A hold keybind stays held while the button is held.
- **Toggle:** flips it, and the button lights up in the accent colour while the toggle is on.
- **Button:** runs its callback.

Buttons made in the tab are saved with the config, with each one's position, size, opacity, lock and hidden state. They work on PC too, so you can test them with the mouse.

## Icons

Anywhere Dotframe takes an icon, you can give a Lucide name (`"house"`), an asset id (`4483362458`) or an `"rbxassetid://..."` string. That covers tabs, labels, notifications (`Image`), and toggle and hold tiles (`Icon`).

About 70 common names are built in, such as `house`, `user`, `settings`, `palette`, `folder`, `gauge`, `bell`, `eye` and `lock`. To use every Lucide name, load the full pack:

1. Save your icon module (the file that returns `{ ["a-arrow-down"] = "rbxassetid://...", ... }`) in the repo as `Icons`.
2. Pass its raw URL when making the window:

```lua
local Window = Dotframe:CreateWindow({
	Name = "My Game",
	Icons = "https://raw.githubusercontent.com/idontcodeoften/NothingLibrary/refs/heads/main/Icons",
})
```

You can also load it later with `Dotframe:SetIcons(urlOrTable)`, which also takes a table, for example from a ModuleScript. Packs can be combined, and a later pack wins when names clash. `Dotframe:GetIcon(name)` returns the asset string for a name.

An unknown name shows a warning once, and the element falls back to its normal look.

## Sidebar

The sidebar shows only tab icons. Hover it to slide it open over the page and show the tab names. On touch screens, tap the logo at the top to open or close it.

## Config files

Configs use the same file functions as Rayfield: `writefile`, `readfile`, `isfile`, `isfolder`, `makefolder`, `listfiles`, `delfile`. If they exist where your script runs, Dotframe uses them automatically.

- **Main file:** `<FolderName>/<FileName>.rfld`. The folder defaults to `Dotframe/Configurations` and the file name defaults to the PlaceId. The JSON format is Rayfield's (colours saved as `{R, G, B}`), so files with the same flag names can be swapped between the two.
- **Named configs:** saved in `<FolderName>/Profiles/<name>.rfld`. The autoload choice is in `Profiles/autoload.txt`.

If those globals are not available, pass your own functions:

```lua
Dotframe:SetFileAdapter({
	write = function(path, text) end,
	read = function(path) return "" end,
	isfile = function(path) return false end,
	isfolder = function(path) return false end,
	makefolder = function(path) end,
	listfiles = function(path) return {} end,
	delfile = function(path) end,
})
```

These calls work from code too: `Dotframe:SaveProfile(name)`, `:LoadProfile(name)`, `:DeleteProfile(name)`, `:ListProfiles()`, `:SetAutoload(name or nil)` and `:GetAutoload()`.

## Built-in tabs

**Configs:** `Window:CreateConfigTab("Configs")`
- Shows where configs are saved and which config autoloads.
- Lets you type a name and save as a new config or overwrite one.
- Lists saved configs, with buttons to load, delete or refresh the list.
- Can set the selected config to autoload when you join, or clear autoload.

**Appearance:** `Window:CreateAppearanceTab("Appearance")`
- Theme, accent colour, window transparency and UI scale.
- Show or hide widgets.
- The key that opens and closes the menu.
- Reduce motion.

The settings in both tabs are ordinary flags (`Dotframe_Theme`, `Dotframe_Accent`, and so on), so they save and load like everything else.

## Floating widgets

Widgets live in their own ScreenGui above the window. They stay on screen when the menu is hidden, and each one is dragged on its own.

```lua
Dotframe:CreateWidget({ Type = "Keybinds", Name = "Keybinds", Elements = { Dash, Sprint }, Flag = "Widget_Keybinds" })
Dotframe:CreateWidget({ Type = "Stats", Flag = "Widget_Stats" })            -- FPS and ping
Dotframe:CreateWidget({ Type = "QuickToggles", Elements = { Shadows, Particles } })
local custom = Dotframe:CreateWidget({ Type = "Custom", Name = "Mine" })   -- put your own UI in custom.Container

Toggle:Pin()            -- shortcut: one element as its own widget
widget:Lock(true)       -- stop it being dragged
widget:SetVisible(false)
widget:Destroy()
```

- **Moving:** drag a widget by its dotted grip. Released near a screen edge, it snaps to that edge.
- **Saving position:** with a `Flag`, its position is saved as a fraction of the screen, so it lands in the same spot on any screen size.
- **Staying in sync:** a widget mirrors its elements both ways. Turning a toggle on in the menu lights it in the widget, and the reverse.
- **Quick toggles on phones:** a `QuickToggles` widget with several toggles becomes one bubble per toggle on touch screens, so each can be placed on its own. Force it with `Separate = true`, or keep them joined with `Separate = false`. With a `Flag`, each bubble saves its position as `Flag_1`, `Flag_2`, and so on.
- **Music:** `Music:ShowWidget()` adds the music player as a widget (see [Music player](#music-player)).

## How it stays fast

- **Animation:** done with TweenService, which runs on the engine side. Each tween setting is created once and reused.
- **Input connections:** a single set of keyboard connections serves every keybind and the menu key. Slider, colour picker, window and widget drags only listen for mouse movement while you are dragging.
- **Theme changes:** each element registers one repaint function, so switching theme updates everything in a single pass.
- **Saving:** several quick changes are written to the file in one save.
- **Building tabs:** rows added together are filtered and laid out once, on the next frame, instead of once per row.
- **Blur and effects:** the blur only updates when something moves, and weather particles are engine-run tweens. Both pause while the menu is hidden.
- **Dot-matrix text:** drawn with a reused set of dots, and used only for titles and numbers.
- **Stats widget:** counts frames cheaply and updates its text twice a second.
- **Callbacks:** each runs in its own thread inside `pcall`. An error shows a notification instead of breaking the menu.
- **Cleanup:** everything is tracked, and `Destroy()` cleans it all up.

## Differences from Rayfield

- **Not included:** the `Discord` setting is ignored.
- **Key system:** works like Rayfield's, plus `Link`, `Validate` and `MaxAttempts`.
- **Tab icons:** Lucide names work as in Rayfield (see Icons). Tabs without an icon show their first letter in dot-matrix.
- **Glass:** the blur behind the window uses the glass-pane trick described above, so it needs graphics quality 8 or higher.
- **Screen space:** the window keeps clear of the Roblox top bar.
