## Neovim 0.5 builtin LSP

Requirements, use your favourite package manager (packer.nvim can track the dependencies automatically):
- https://github.com/neovim/nvim-lspconfig
- https://github.com/nvim-lua/plenary.nvim
- https://github.com/edwinb/idris2-vim (for syntax only)

Add the following line of codes to your neovim configuration, it's lua code so if used within a `.vim` file you may need to wrap it between `lua << EOF` and `EOF`
```lua
local lspconfig = require('lspconfig')
local configs = require('lspconfig/configs')
if not lspconfig.idris2_lsp then
  configs.idris2_lsp = {
    default_config = {
      cmd = {'idris2-lsp'}; -- if not available in PATH, provide the absolute path
      filetypes = {'idris2'};
      on_new_config = function(new_config, new_root_dir)
        new_config.cmd = {'idris2-lsp'}
        new_config.capabilities['workspace']['semanticTokens'] = {refreshSupport = true}
      end;
      root_dir = function(fname)
        local scandir = require('plenary.scandir')
        local find_ipkg_ancestor = function(fname)
          return lspconfig.util.search_ancestors(fname, function(path)
            local res = scandir.scan_dir(path, {depth=1; search_pattern='.+%.ipkg'})
            if not vim.tbl_isempty(res) then
              return path
            end
          end)
        end
        return find_ipkg_ancestor(fname) or lspconfig.util.find_git_ancestor(fname) or vim.loop.os_homedir()
      end;
      settings = {};
    };
  }
end
-- Semantic highlightning support is not yet on the main branch, PR#39 is needed
-- if you are on the main branch, remove the if in on_attach, the handlers and the highlight commands.
-- Flag to enable semantic highlightning on start, if false you have to issue a first command manually
local autostart_semantic_highlightning = true
lspconfig.idris2_lsp.setup {
  on_init = custom_init, -- remove this line if you don't have a customized init function
  on_attach = function(client)
    if autostart_semantic_highlightning then
      vim.lsp.buf_request(0, 'textDocument/semanticTokens/full',
        { textDocument = vim.lsp.util.make_text_document_params() }, nil)
    end
    custom_attach(client) -- remove this line if you don't have a customized attach function
  end,
  autostart = true,
  handlers = {
    ['workspace/semanticTokens/refresh'] = function(err, method, params, client_id, bufnr, config)
      if autostart_semantic_highlightning then
        vim.lsp.buf_request(0, 'textDocument/semanticTokens/full',
          { textDocument = vim.lsp.util.make_text_document_params() }, nil)
      end
      return vim.NIL
    end,
    ['textDocument/semanticTokens/full'] = function(err, method, result, client_id, bufnr, config)
      -- temporary handler until native support lands
      local function modifiers_from_number(x, modifiers_table)
        local function get_bit(n, k)
          return bit.band(bit.rshift(n, k), 1)
        end

        local modifiers = {}
        for i = 0, #modifiers_table - 1 do
          local bit = get_bit(x, i)
          if bit == 1 then
            table.insert(modifiers, 1, modifiers_table[i + 1])
          end
        end
      end

      local client = vim.lsp.get_client_by_id(client_id)
      local legend = client.server_capabilities.semanticTokensProvider.legend
      local token_types = legend.tokenTypes
      local token_modifiers = legend.tokenModifiers
      local data = result.data

      local tokens = {}
      local prev_line, prev_start = nil, 0
      for i = 1, #data, 5 do
        local delta_line = data[i]
        prev_line = prev_line and prev_line + delta_line or delta_line
        local delta_start = data[i + 1]
        prev_start = delta_line == 0 and prev_start + delta_start or delta_start
        local token_type = token_types[data[i + 3] + 1]
        local modifiers = modifiers_from_number(x, token_modifiers)
        if delta_line == 0 and tokens[prev_line + 1] then
          table.insert(tokens[prev_line + 1], #tokens, {
            start_col = prev_start,
            length = data[i + 2],
            type = token_type,
            modifiers = modifiers,
          })
        else
          tokens[prev_line + 1] = {
            {
              start_col = prev_start,
              length = data[i + 2],
              type = token_type,
              modifiers = modifiers
            }
          }
        end
      end

      local ns = vim.api.nvim_create_namespace('nvim-lsp-semantic')
      for line, ts in pairs(tokens) do
        vim.api.nvim_buf_clear_namespace(bufnr, ns, line - 1, line)
        for _, token in pairs(ts) do
          vim.api.nvim_buf_add_highlight(bufnr, ns, 'LspSemantic_' .. token.type, line - 1, token.start_col, token.start_col + token.length)
        end
      end
    end
  },
}
-- Set here your preferred colors for semantic values
vim.cmd [[highlight LspSemantic_type guifg=...]]     -- Type constructors
vim.cmd [[highlight LspSemantic_function guifg=...]] -- Functions names
vim.cmd [[highlight LspSemantic_struct guifg=...]]   -- Data constructors
vim.cmd [[highlight LspSemantic_variable guifg=...]] -- Bound variables
vim.cmd [[highlight LspSemantic_keyword guifg=...]]  -- Keywords

-- Add the following command to a mapping if you want to send a manual request for semantic highlight
-- :lua vim.lsp.buf_request(0, 'textDocument/semanticTokens/full', {textDocument = vim.lsp.util.make_text_document_params()}, nil)
```

## Visual Studio Code

Refer to: https://github.com/bamboo/idris2-lsp-vscode