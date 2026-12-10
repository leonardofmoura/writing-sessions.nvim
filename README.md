# ✒️ writing-sessions.nvim

A minimal plugin to monitor writing metrics in neovim.

<!-- panvimdoc-ignore-start -->
<img width="1244" height="661" alt="Writing Session example" src="https://github.com/user-attachments/assets/d65336ab-7a7c-4245-9911-e3e57000c540" />
<!-- panvimdoc-ignore-end -->

## Features

- **Session Tracking:** Start and stop writing sessions using simple commands.
- **Live Session Progress:** Check the status of your session at any time either via notification or your statusline.
- **Writing metrics:** Monitor the length of your session, how many words you wrote, and your current WPH (words per hour).


## Requirements

- Neovim >= 0.8.0 (older versions currently untested).
- a [patched font](https://www.nerdfonts.com/) for icon display (configurations for unpatched font support coming soon).

## Installation

You can install this plugin with your package manager of choice.

Using [lazy.nvim](https://github.com/folke/lazy.nvim):

```lua
{
  "leonardofmoura/writing-sessions.nvim"
}
```

Currently `writing-sessions` does not need any further configuration.

## Usage

### Commands

This plugin offers the following commands:


| Command   | Description   |
|--------------- | --------------- |
| `:WritingStart`   | Start a new writing session, capturing current word count |
| `:WritingProgress` | Show the current session stats in a notification (time, word count and WPH) |
| `:WritingStop`   | Terminate current session and display session summary in a notification (time, word count and WPH) |
| `:WritingResume`   | Resume the previosuly terminated writing session. This command can be used in combination with `:WritingStop` to resume/pause a session until a new session is started |

### Visualization

Writing session notifications use the format: `total words | session durarion | wph`

### Statusline integration

To see your session progress in real time, you can add the `get_statusline_info` function in your statusline configuration. This will display session time and the number of words written in the current session (further configuration coming soon).

Using [lualine](https://github.com/nvim-lualine/lualine.nvim) to display as the first item on the right section of the screen:

```lua
{
  sections = {
    lualine_x = {
      { require("writing-sessions").get_statusline_info }
      -- your remaining configuration
    }
  }
}
```

<!-- panvimdoc-ignore-start -->
It looks like this:

<img width="2060" height="25" alt="image" src="https://github.com/user-attachments/assets/42e1ee69-69b8-4a0a-bd02-a3dc29edc673" />
<!-- panvimdoc-ignore-end -->
