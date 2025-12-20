Integrate occurrence.nvim with [multicursor.nvim](https://github.com/jake-stewart/multicursor.nvim) to create a powerful multicursor workflow.

## Overview

This integration allows you to:

1. Change (using `c` operator) all occurrences simultaneously with a cursor at each location
2. Use `I` and `A` operators to place cursors at the start/end of marks

## Example: multicursor change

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
        end
        return function(done)
          -- Get updated range, as we're modifying the buffer as we go,
          -- and marks may have shifted.
          local range = assert(ctx.occurrence.extmarks:get_mark(current.id))
          -- Clear the occurrence text to prepare for multicursor input
          vim.api.nvim_buf_set_text(
            ctx.occurrence.buffer,
            range.start.line,
            range.start.col,
            range.stop.line,
            range.stop.col,
            {}
          )
          -- Add a cursor at the occurrence position
          ctx.mc.action(function(cursors)
            if current.index == 1 then
              cursors:mainCursor():setPos(range.start:to_pos())
            else
              cursors:addCursor():setPos(range.start:to_pos())
            end
            -- After processing the last occurrence,
            -- exit occurrence mode and enter insert mode
            if current.index >= #ctx.marks then
              vim.schedule(function()
                ctx.occurrence:dispose()
                vim.cmd.startinsert()
              end)
            end
            done(true) -- `true` yanks the occurrence text to the current register
          end)
        end
      end,
    },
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

### How It Works

1. **Before hook:** Checks if multicursor.nvim is available, stores in context
2. **Operator (async):** For each mark:
   - Gets the current range (may have shifted from previous edits)
   - Clears the text at that position
   - Adds a cursor via multicursor.nvim
   - On last mark: disposes occurrence and enters insert mode
3. **Returns `true`:** Yanks original text to register (like normal `c`)

#### Getting Updated Ranges

```lua
local range = assert(ctx.occurrence.extmarks:get_mark(current.id))
```

Since we're modifying the buffer as we process marks, positions shift, we need to get the current range from extmarks rather than using the cached `current.range`.

Note that this is different from how most occurrence operators work, which typically return string values that will be inserted at the mark positions after processing all occurrences, rather than directly modifying the buffer.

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
if current.index >= #ctx.marks then
  vim.schedule(function()
    ctx.occurrence:dispose()
    vim.cmd.startinsert()
  end)
end
```

Dispose occurrence and enter insert mode after processing the last mark. Use `vim.schedule` to ensure mode change happens after operator completes.

## Example: Adding cursors before/after occurrences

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

### How It Works

1. **Before hook (async):**
   - Creates all cursors at once
   - Disposes occurrence
   - Returns control to multicursor
2. **Operator:** No-op (returns `false`)

## See Also

- [multicursor.nvim documentation](https://github.com/jake-stewart/multicursor.nvim)
- [Custom Operators](Custom-Operators) - Learn about async operators
- [Integrations](Integrations) - Other integrations
