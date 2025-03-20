## Contents

1. <a href="#lobster-editor">Lobster Editor</a>
2. <a href="#player">Player</a>
3. <a href="#download-directory">Download Directory</a>
4. <a href="#provider">Provider</a>
5. <a href="#history">History</a>
6. <a href="#subtitle-language">Subtitle Language</a>
7. <a href="#history-file">History File</a>
8. <a href="#rofi">Rofi</a>
9. <a href="#image-preview">Image Preview</a>

## Introduction

Lobster-rs is a rust CLI tool that scrapes [flixhq](https://flixhq.to) and allows you to stream and download movies and tv shows, with various features such as history, image previews, and more.

## Lobster Editor

- By default, this value is set to the `$VISUAL` environment variable, or `$EDITOR` if `$VISUAL` is not set.
- You can also edit your configuration manually (which is located at `~/.config/lobster-rs/config.toml` by default)
- Both a terminal and graphical editor can be used

To then use this feature, you can run the following command:

```sh
lobster-rs -e
```

## Player

- The `player` variable is used to set the default player for lobster to use
- By default, this value is set to `mpv`
- You can change this value by setting the `player` variable in your lobster-rs configuration file
- The current list of supported players is:
  - [mpv](https://mpv.io)
  - [vlc](https://www.videolan.org/vlc/index.html)
  - [iina](https://iina.io) (macOS only)
  - [celluloid](https://celluloid-player.github.io) (Linux only)
  - [syncplay](https://syncplay.pl) (please check the [syncplay](https://github.com/eatmynerds/lobster-rs#-s----syncplay-argument) section of the README for more information)

Example (using celluloid):

```toml
player = "celluloid"
```

NOTE: only `mpv` supports the history feature, other players can only be used to stream content


## Download Directory

- The `download` variable is used to set the default download directory for lobster-rs to use
- By default, this value is set to the current directory the user is in
- You can change this value by setting the `download` variable in your lobster-rs configuration file
- The `download` variable can be set to any directory, but it is recommended to set it to a directory that is not temporary, as the script will not check if the directory exists before downloading the video

Example:

```toml
download = "/home/nerds/Videos"
```

To then use this feature, you can run the following command:

```sh
lobster-rs -d
```

## Provider

- The `provider` variable is used to set the default provider for lobster to use
- By default, this value is set to `Vidcloud`
- Here is a list of the currently supported providers:
  - Upcloud
  - Vidcloud

Example (using Vidcloud):

```toml
provider = "Vidcloud"
```

## History

- The `history` variable is used to set the default history feature for lobster to use
- By default, this value is set to `false`
- The history feature allows you to keep track of the movies and tv shows you have watched, while also allowing you to conveniently resume them from the exact second you left off (similar to YouTube or Netflix)
- This feature requires you to use `mpv` as your player.
- Accepted values are `false` and `true`

Example of how to enable the history feature:

```toml
history = true
```

To then use this feature, you can run the following command, in order to view your current history:

```sh
lobster-rs -c
```

## Subtitle Language

- The `subs_language` variable is used to set the default subtitle language for lobster to use
- By default, this value is set to `English`
- This variable can be set to any language that is supported by the provider you are using

Example (using spanish):

```toml
subs_language = "Spanish"
```

## Rofi

- The `use_external_menu` variable is used to tell lobster whether to use rofi or fzf as the selection menu
- By default, this value is set to `false` (meaning fzf will be used)
- The purpose of this feature is to allow you to use rofi as the selection menu, which will allow you to use the script without having to launch a terminal windows
- Make sure you have `rofi` installed
- Accepted values are `false` and `true`

Example:

```toml
use_external_menu = true
```

## Image Preview

- The `image_preview` variable is used to set the default image preview feature for lobster to use
- By default, this value is set to `false`
- The image preview feature allows you to preview the posters of movies and tv shows during the selection process
- Accepted values are `false` and `true`
- To use this feature:

  - Using fzf:

    - You must have [`chafa`](https://github.com/hpjansson/chafa) installed along with [`sixel`](https://github.com/saitoha/libsixel)

  - Using rofi:
    - Make sure your `rofi` configuration has `show-icons` set to `true`, otherwise the feature will not work

Example using fzf:

```toml
image_preview = true
```

Example using rofi (with a custom theme):

```sh
use_external_menu = true
image_preview = true
```