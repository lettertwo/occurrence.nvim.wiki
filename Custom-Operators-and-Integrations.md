# Custom Operators

> TODO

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

# Integrations

occurrence.nvim can be integrated with other plugins to create powerful workflows. This page provides details about techniques for integration, and subsequent pages provide examples of integrating with popular plugins.

Integrations leverage:

- **Custom operators** - Call into other plugins from occurrence operators
- **Before hooks** - Setup phase for user prompts or state initialization
- **Async API** - Handle async plugin APIs, or integrate with LSP, async APIs like `vim.ui.input`, etc.
- **Events** - React to occurrence lifecycle changes

See [Custom Operators](#custom-operators) and the [API Reference](API-Reference) for the building blocks.

Have an integration to share? Please contribute to the [wiki](https://github.com/lettertwo/occurrence.nvim/wiki)!

## Example Integrations

These examples are fully implemented and can be copied into your configuration.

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

## See Also

- [API Reference](API-Reference)

```

```
