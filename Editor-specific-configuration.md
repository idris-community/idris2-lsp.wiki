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
lspconfig.idris2_lsp.setup {
  on_init = custom_init,
  on_attach = custom_attach,
  autostart = true,
}
```

## Visual Studio Code

Refer to: https://github.com/bamboo/idris2-lsp-vscode