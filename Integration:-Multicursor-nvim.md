On Neovim 0.13+, occurrence.nvim hands marked occurrences to Neovim's built-in [`:h multicursor`](https://neovim.io/doc/user/repeat/#_multiple-cursors) with no configuration. The recipe further down this page is for older Neovim, using the third-party [multicursor.nvim](https://github.com/jake-stewart/multicursor.nvim).

## Native multicursor (Neovim 0.13+)

Nothing to set up. When the running Neovim exposes `vim.api.nvim_mcursor`, these keys are bound automatically in occurrence mode:

- `Q` converts all marks (or, in visual mode, the marks in the selection) to native cursors.
- `I` / `A` convert the marks within a motion to cursors on their first or last character, e.g. `Iip`, `Aip`. After `Aip`, press `a` to append after every occurrence.
- `c` deletes the marks in a motion, places cursors, and enters insert (`cip`, or `coip` in operator-pending mode). This replaces the prompt-based `change` as the default `c`; restore the prompt with `operators = { c = "change" }`.

Each of these disposes occurrence mode and hands the buffer to Neovim, since native multicursor has no mode of its own for occurrence to track. Cursors start in follow-mode (`:h q=`), so motions replay at every cursor; set `follow_cursors = false` to turn that off, or press `q=` after the handoff to toggle it. On Neovim without `nvim_mcursor` these keys are not bound, so the plugin behaves as it always has.

See the [README](https://github.com/lettertwo/occurrence.nvim?tab=readme-ov-file#native-multicursor) for the full option and operator reference.

---

## Using multicursor.nvim (Neovim < 0.13)

Integrate occurrence.nvim with [multicursor.nvim](https://github.com/jake-stewart/multicursor.nvim) to create a powerful multicursor workflow.

## Overview

This integration allows you to:

1. Change (using `c` operator) all occurrences simultaneously with a cursor at each location
2. Use `I` and `A` operators to place cursors at the start/end of marks

## Changing Occurrences with Multiple Cursors

Add this to your occurrence.nvim setup:

```lua
require("occurrence").setup({
  operators = {
    -- Override builtin change operator to use multicursor.nvim,
    -- falling back to the default behavior if multicursor.nvim is not available.
    ["change"] = {
      desc = "Change marked occurrences",
      before = function(marks, ctx)
        local ok, multicursor = pcall(require, "multicursor-nvim")
        if not ok then
          -- Fallback to builtin change operator
          return require("occurrence.api").change.before(marks, ctx)
        else
          ctx.mc = multicursor
        end
      end,
      operator = function(current, ctx)
        if ctx.mc == nil then
          -- Fallback to builtin change operator
          return require("occurrence.api").change.operator(current, ctx)
        else
          return {}
        end
      end,
      after = function(marks, ctx)
        if ctx.mc ~= nil then
          ctx.mc.action(function(cursors)
            for i, mark in ipairs(marks) do
              if i == 1 then
                cursors:mainCursor():setPos(mark[2].start:to_pos())
              else
                cursors:addCursor():setPos(mark[2].start:to_pos())
              end
            end
            ctx.occurrence:dispose()
            vim.cmd.startinsert()
          end)
        end
      end,
    },
  }
})
```

### Usage

1. **Mark occurrences:** Press `go` on a word (or use visual selection)
2. **Spawn cursors:** Press `c` (change operator)
3. **Edit simultaneously:** Type your changes - all cursors update together
4. **Exit:** Press `<Esc>` to exit insert mode

**Example:**

```
Before: foo bar foo baz foo
         ^
1. Press 'go' on 'foo' -> marks all 'foo'
2. Press 'c' -> spawns 3 cursors, enters insert mode
3. Type 'hello<esc>' -> "hello bar hello baz hello"
```

### How it Works

1. **Before hook:** Checks if multicursor.nvim is available, stores in context
2. **Operator:** For each mark:
   - Clears the text at that position
3. **After hook:** Creates cursors at each updated mark position, disposes occurrence, enters insert mode

#### Builtin Operator Fallback

```lua
before = function(marks, ctx)
  local ok, multicursor = pcall(require, "multicursor-nvim")
  if not ok then
    return require("occurrence.api").change.before(marks, ctx)
  end
  ctx.mc = multicursor
end
```

This allows the operator to work even if multicursor.nvim isn't installed.

#### Disposing and Mode Switching

```lua
after = function(marks, ctx)
  ctx.occurrence:dispose()
  vim.cmd.startinsert()
end
```

Dispose occurrence and enter insert mode after processing the marks.

## Adding Cursors Before or After Occurrences

Add this to your `occurrence.nvim` setup:

```lua
require("occurrence").setup({
  operators = {
    ["I"] = {
      desc = "Add cursors at marked occurrences",
      before = function(marks, ctx)
        local ok, multicursor = pcall(require, "multicursor-nvim")
        if ok and multicursor then
          return function(done)
            multicursor.action(function(cursors)
              for i, mark in ipairs(marks) do
                if i == 1 then
                  cursors:mainCursor():setPos(mark[2].start:to_pos())
                else
                  cursors:addCursor():setPos(mark[2].start:to_pos())
                end
              end
              done(false)
              ctx.occurrence:dispose()
            end)
          end
        end
        return false
      end,
      operator = function()
        -- Operator is a no-op since work is done in before hook
        return false
      end,
    },
    ["A"] = {
      desc = "Add cursors after marked occurrences",
      before = function(marks, ctx)
        local ok, multicursor = pcall(require, "multicursor-nvim")
        if ok and multicursor then
          return function(done)
            multicursor.action(function(cursors)
              for i, mark in ipairs(marks) do
                if i == 1 then
                  cursors:mainCursor():setPos(mark[2].stop:to_pos())
                else
                  cursors:addCursor():setPos(mark[2].stop:to_pos())
                end
              end
              done(false)
              ctx.occurrence:dispose()
            end)
          end
        end
        return false
      end,
      operator = function()
        -- Operator is a no-op since work is done in before hook
        return false
      end,
    },
  }
})
```

### Usage

1. **Mark occurrences:** Select word/pattern
2. **Place cursors:** Press `I` to place cursors at start of each mark

**Example:**

```
Before: foo bar foo
         ^
1. Press 'go' -> marks both 'foo'
2. Press 'I' -> cursors at start of each 'foo'
3. Type 'pre_' -> "pre_foo bar pre_foo"
```

`A` is similar to `I`, but places cursors at the end of each mark.

### How it Works

1. **Before hook (async):**
   - Creates all cursors at once
   - Disposes occurrence
   - Returns control to multicursor
2. **Operator:** No-op (returns `false`)

## See Also

- [multicursor.nvim documentation](https://github.com/jake-stewart/multicursor.nvim)
- [Custom Operators and Integrations](Custom-Operators-and-Integrations)
- [API Reference](https://github.com/lettertwo/occurrence.nvim?tab=readme-ov-file#api-reference)
