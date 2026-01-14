# Custom Operators

You can define custom operators to work with occurrences by configuring the `operators` table in `require("occurrence").setup({...})`.

## Feedkeys Operators

Custom operators can be defined as strings representing key sequences to be fed to Neovim for a visual selection of each marked occurrence. This allows leveraging existing vim commands or macros as operators.

If the key sequence will operate when in visual mode, it can be defined as just the sequence:

```lua
require("occurrence").setup({
  operators = {
    ["~"] = {
      desc = "Swap case using ~",
      operator = "~",
    }
  }
})
```

Otherwise, you can define the full command to operate on the selection:

```lua
require("occurrence").setup({
  operators = {
    ["g@q"] = {
      desc = "Apply @q macro to each occurrence",
      operator = ":'<'>normal @q<CR>",
    }
  }
})
```

## Function Operators

Custom operators can be defined as Lua functions that process each marked occurrence. The function receives information about the current mark being processed and can return replacement text or perform side effects, and can optionally execute asynchronously.

### Basic Function Operator

```lua
require("occurrence").setup({
  operators = {
    ["gU"] =  {
      desc = "Convert to uppercase",
      operator = function(mark, ctx)
        local text = table.concat(mark.text, "\n")
        return vim.fn.toupper(text)
      end
    }
  }
})
```

The operator function receives two parameters:

- `mark`: Information about the current occurrence being processed
  - `mark.index`: 1-based index among all marks
  - `mark.id`: Extmark ID
  - `mark.range`: Range of the mark with `start` and `stop` positions
  - `mark.text`: Array of lines as strings

- `ctx`: Operator Context
  - `ctx.occurrence`: The Occurrence instance
  - `ctx.marks`: All marks being processed
  - `ctx.mode`: Mode the operator was triggered in (`"n"`, `"v"`, or `"o"`)
  - `ctx.register`: Register available for the operation (if applicable)

### Operator Return Values

Function operators can return different values to control behavior:

```lua
-- Return a string to replace the mark
operator = function(mark, ctx)
  return "replacement"
end

-- Return array of strings for multi-line replacement
operator = function(mark, ctx)
  return { "line 1", "line 2" }
end

-- Return nil or true for side-effect only (mark will be unmarked)
operator = function(mark, ctx)
  print("Processing mark " .. mark.index)
  return nil -- or return true to also yank to register
end

-- Return false to cancel the remaining operations.
operator = function(mark, ctx)
  if some_condition then
    return false -- Stop processing all marks
  end
  return "replacement"
end
```

### Async Operators

For operations requiring asynchronous work (LSP requests, external commands, user input), return a function that accepts a `done` callback:

```lua
require("occurrence").setup({
  operators = {
    format_with_prettier = {
      desc = "Format with prettier",
      operator = function(mark, ctx)
        -- Return async operator function
        return function(done)
          local text = table.concat(mark.text, "\n")
          vim.system(
            { "prettier", "--stdin-filepath", "file.js" },
            { stdin = text },
            function(result)
              if result.code == 0 then
                -- Call done with replacement text
                done(vim.split(result.stdout, "\n"))
              else
                -- Can return false to cancel
                done(false)
              end
            end
          )
        end
      end,
      batch_size = 5, -- Optional: limit concurrent operations (default: 10)
    },
  }
})
```

### Operator Before Hook

For operations that need setup before processing marks (like prompting the user), use the `before` hook.

The `before` function receives two parameters:

- `marks`: Array of all marks being processed
- `ctx`: Operator Context (same as for `operator` function)

and can return:

- `nil` or `true` to proceed with the operation
- `false` to cancel the operation
- or a function that accepts `done` callback for async setup
- when async, call `done()` when setup is complete, or `done(false)` to cancel

A common pattern is to store setup results in the `ctx` object for access in the `operator` function.

For example, prompting the user for a transformation choice before processing marks:

```lua
require("occurrence").setup({
  operators = {
    ["g~"] = {
      desc = "Transform with user choice",
      before = function(marks, ctx)
        -- Async setup - prompt user
        return function(done)
          vim.ui.select({ "uppercase", "lowercase", "reverse" }, {
            prompt = "Choose transformation:",
          }, function(choice)
            if not choice then
              done(false) -- Cancel if user cancels
            else
              ctx.user_choice = choice -- Store in context
              done() -- Signal setup complete
            end
          end)
        end
      end,
      operator = function(mark, ctx)
        -- Access user's choice from context
        local choice = ctx.user_choice
        local text = table.concat(mark.text, "\n")
        if choice == "uppercase" then
          return vim.fn.toupper(text)
        elseif choice == "lowercase" then
          return vim.fn.tolower(text)
        else
          return text:reverse()
        end
      end
    },
  }

})
```

### Operator After Hook

You can also define an `after` hook to run once after all marks have been processed. This can be useful for cleanup or final actions.

For example, you might want to dispose of the occurrence after processing, regardless of how many marks were processed:

```lua
require("occurrence").setup({
  operators = {
    my_operator = {
      desc = "My operator with after hook",
      operator = function(mark, ctx)
        -- Process each mark
      end,
      after = function(marks, ctx)
        print("Processed " .. #marks .. " marks.")
        ctx.occurrence:dispose()
      end,
    }
  }
})
```

**Key points about operators:**

- The `before` hook runs once before processing marks and receives a list of all marks
- The `operator` function runs for each mark and receives the current mark
- The `after` hook runs once after all marks are processed and receives the list of processed marks
- Both `before` and `operator` can be async by returning a function that accepts `done`
- Async operations are sized to 10 concurrent operations by default (configurable via `batch_size`)
- Returning a string or array from `operator` (or passing a string to `done`) replaces the occurrence text
- Returning `false` from `before` or `operator` (or passing `false` to `done`) cancels further processing
- Returning `nil` or `true` from `operator` (or passing `nil` or `true` to `done`) performs side effects (like yanking to register) only (no text replacement)
- The `ctx` object can be used to share state between `before`, `operator`, and `after` hooks
- The `after` hook recieves the list of processed marks with updated locations, as they may have changed during processing

## Fixed Operators

A custom operator defined via `operators` will always expect a motion or visual selection.
To define a custom operator that operates on a fixed motion, define it as a keymap instead.
For example, you could define operators that work on marked occurrences on the current line:

```lua
require("occurrence").setup({
  -- Define them as custom keymaps:
  keymaps = {
    -- dd - Delete marked occurrences on current line
    ["dd"] = {
      mode = "n",
      desc = "Delete marked occurrences on line",
      callback = function(occ)
        local range = require("occurrence.Range").of_line()
        occ:apply_operator("delete", { motion = range, motion_type = "line" })
      end,
    },
    -- D - Delete marked occurrences from cursor to end of line
    ["D"] = {
      mode = "n",
      desc = "Delete marked occurrences from cursor to end of line",
      callback = function(occ)
        occ:apply_operator("delete", { motion = "$" })
      end,
    },
  },
})
-- or use the `OccurrenceActivate` autocmd to set them up.
vim.api.nvim_create_autocmd("User", {
  pattern = "OccurrenceActivate",
  callback = function(e)
    local occurrence = require("occurrence").get(e.buf)
    if occurrence and not occurrence:is_disposed() then
      -- cc - Change marked occurrences on current line
      occurrence.keymap:set("n", "cc", function()
        local range = require("occurrence.Range").of_line()
        occurrence:apply_operator("change", { motion = range, motion_type = "line" })
      end, { desc = "Change marked occurrences on line" })
      -- C - Change marked occurrences from cursor to end of line
      occurrence.keymap:set("n", "C", function()
        occurrence:apply_operator("change", { motion = "$" })
      end, { desc = "Change marked occurrences from cursor to end of line" })
    end
  end,
})
```

## Integrations

occurrence.nvim can be integrated with other plugins to create powerful workflows. This page provides details about techniques for integration, and subsequent pages provide examples of integrating with popular plugins.

Integrations leverage:

- **Custom operators** - Call into other plugins from occurrence operators
- **Before hooks** - Setup phase for user prompts or state initialization
- **After hooks** - Cleanup or finalization after all marks are processed
- **Async API** - Handle async plugin APIs, or integrate with LSP, async APIs like `vim.ui.input`, etc.
- **Events** - React to occurrence lifecycle changes

See [Custom Operators](#custom-operators) and the [API Reference](API-Reference) for the building blocks.

Have an integration to share? Please contribute to the [wiki](https://github.com/lettertwo/occurrence.nvim/wiki)!

### [multicursor.nvim](Integration:-Multicursor-nvim)

Integrate with [multicursor.nvim](https://github.com/jake-stewart/multicursor.nvim) to:

- Override the `change` operator to spawn multiple cursors at marked occurrences
- Add custom `I` and `A` operators for cursor placement
- Seamlessly transition from occurrence mode to multicursor editing

### [mini.surround](Integration:-Mini-surround)

Integrate with [mini.surround](https://github.com/echasnovski/mini.surround) to:

- Add a `gs` operator to surround all marked occurrences
- Prompt for surround characters (quotes, brackets, tags, etc.)
- Respect mini.surround's configuration

### [Snacks picker](Integration:-Snacks-picker)

Integrate with [snacks.nvim picker](https://github.com/folke/snacks.nvim/blob/main/docs/picker.md) to:

- Use snacks picker to see all occurrences
- Use snacks picker to toggle marks on occurrences
- Use snacks picker filtering to quickly mark only matching occurrences

## Common Patterns

### Fallback to Built-in Operators

```lua
operators = {
  my_operator = {
    before = function(marks, ctx)
      local ok, plugin = pcall(require, "some-plugin")
      if not ok then
        -- Fallback to built-in operator
        return require("occurrence.api").some_builtin.before(marks, ctx)
      end
      ctx.plugin = plugin
    end,
    operator = function(current, ctx)
      if not ctx.plugin then
        return require("occurrence.api").some_builtin.operator(current, ctx)
      end
      -- Use plugin
    end
  }
}
```

### Async User Input

```lua
before = function(marks, ctx)
  return function(done)
    vim.ui.input({ prompt = "Enter value: " }, function(input)
      if not input then
        done(false) -- Cancel
      else
        ctx.user_input = input -- Store input in context for use in operator
        done() -- Continue
      end
    end)
  end
end
```

### Post-Operator Cleanup

```lua
operator = function(current, ctx)
  return function(done)
    -- After processing last mark
    if current.index >= #ctx.marks then
      vim.schedule(function()
        ctx.occurrence:dispose()
        vim.cmd.startinsert() -- or any other mode
      end)
    end
    done()
  end
end
```

### Reading from Register

```lua
operator = function(_, ctx)
  if ctx.register == nil then
  local text = ctx.register.text
    -- Clear register to avoid writing the text back to it.
    -- Note that this is only effective for the current occurrence;
    -- the next occurrence will have access to the register.
    ctx.register = nil
    -- Without clearing the register above, this would result in
    -- the `current.text` we are replacing being added to `ctx.register`.
    return text
  end
end

```

### Yanking to Register

Returning a 'truthy' value (`string | string[] | true`) from an operator will replace the occurrence text and yank `current.text` to `ctx.register`:

```lua
operator = function(current, ctx)
  -- This will replace `current.text` in the buffer with "replacement text"
  -- and write the value of `current.text` to `ctx.register`.
  return "replacement text"
end
```

or the async form:

```lua
operator = function(current, ctx)
  return function(done)
    -- `true` will yank the value of `current.text` to `ctx.register`.
    done(true)
  end
end
```

You can also manipulate `ctx.register` directly:

```lua
operator = function(current, ctx)
  if ctx.register ~= nil then
    -- Manually add a line of text to the register
    ctx.register:add("some text")
  end
end
```

Note that a return value of `nil` or `false` will not modify the register, with the difference being that `false` will also cancel additional processing of occurrences.

### Replacing without yanking to Register

```lua
operator = function(current, ctx)
  -- This will replace `current.text` in the buffer with "replacement text"
  -- without writing the value of `current.text` to `ctx.register`.
  ctx.register = nil
  return "replacement text"
end
```

## See Also

- [API Reference](https://github.com/lettertwo/occurrence.nvim?tab=readme-ov-file#api-reference)
