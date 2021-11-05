# scriptConfig
scriptconfig is a config file that affects various parts of the installation, going from changing what tool to use for selection to various toggles for all the shells.

The initial goal was to create a central place to tweak these settings and have various scripts respect them.

## Location
On a standard install this file will be in `$SCDF_Root/config/scriptConfig`, for most people this will be `$HOME/.config/scraft/config/scriptConfig`

## Options
The file is split into sections where each section affects a different part on the installation.

### Global
Settings here will be used in almost every script and are expected to be filled in

#### SCDF_SelectionTool
What program to use to prompt the user, for now this should be dmenu since it is the only supported option.

type: string  
defalt: 'dmenu'

### Wallpaper
extra hooks for the wallpaper script, this also has options for other programs which rely on pywal

#### SCDF_UsePywal
Whether to enable the use of pywal, many other options expect this to be enabled to get the wallpaper colorscheme

type: boolean  
default: false

#### SCDF_WallpaperSetter
What program to use to set the wallpaper (only supports feh for now)

type: string  
default: 'feh'

#### SCDF_WallpaperPath
Where to find the wallpaper files (path to folder with '/' at the end)

type: string  
default: "$HOME/images/wallpapers/"

#### SCDF_PywalShell
Whether to use pywal colors in the shell (bash, zsh, fish)

type: boolean  
default: false  
requires: SCDF_UsePywal

#### SCDF_PywalShellAsync
Whether to load the pywal color asynchronously

type: boolean  
default: true  
requires: SCDF_PywalShell = true

#### SCDF_PywalTTY
Whether to use pywal colors in the TTY

type: boolean  
default: false  
requires: SCDF_UsePywal = true & SCDF_PywalShell = true

#### SCDF_PywalDiscordHook
Whether to update the pywal discord theme (requires a theme loader for discord)

type: boolean  
default: false
requires: SCDF_UsePywal = true

### Shell
The settings here affect the shell specific configuration options, this unifies all the configs from the individual shells.

#### SCDF_ManPager
What program to use for man, if empty uses system default (usually less).  
WARNING: While you can use standard vim, it is recomended to use neovim instead as it improves over vim in various ways.

type: string  
default: "bat"  
supported: bat, nvim, vim, less

#### SCDF_ScriptsInShell
Whether to add the scripts directory to your path.

type: boolean  
default: false

#### SCDF_UseTheFuck
Whether to enable The Fuck, depends on TheFuck being installed.

type: boolean  
default: false

#### SCDF_LocalBinPath
Whether to add "$HOME/.local/bin/" to $PATH

type: boolean  
default: false

#### SCDF_LsProvider
What backend command to use for `ls`, `lsa`, `ll`, and `lla`, if empty system default is used  
INFO: if you want the icons make sure to set `$SCDF_UseNerd=true`

type: string  
default: "lsd"
supported: "ls", "lsd", "exa"

### Zsh
This is zsh specific configuration, this mainly includes suggestions and syntax highlighting.

#### SCDF_AutoSuggestions
Whether to enable autosuggestions.

type: boolean  
default: true

#### SCDF_SyntaxHighlight
Whether to enable syntax highlighting

type: boolean  
default: true