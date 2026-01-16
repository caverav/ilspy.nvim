# ilspy.nvim

Automatically decompile `.dll` files in Neovim with `ilspycmd`.

## Requirements

- Neovim 0.8+ (0.10+ recommended for async `vim.system`)
- `ilspycmd` on your PATH

Install `ilspycmd` with Nix:

```sh
nix shell nixpkgs#ilspycmd
```

## Install

Use your plugin manager of choice, then add:

```lua
require("ilspy").setup()
```

## Configuration

```lua
require("ilspy").setup({
  cmd = { "ilspycmd" },
  args = {},
  filetype = "cs",
  autocmd = true,
})
```

## Usage

Opening a `.dll` buffer will show decompiled output instead of raw bytes.

You can also re-run decompilation:

```
:ILSpyDecompile
```

Or decompile a specific file:

```
:ILSpyDecompile /path/to/MyAssembly.dll
```
