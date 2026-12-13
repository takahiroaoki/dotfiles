# Setup

Notes: These setup prosedures are done automatically in the `agent_workspace_*` VM. If something is wrong in it, re-execute `mise bootstrap` on `~/dotfiles`.

1. Install git, curl if not installed yet.
   ```
   # Mac for example
   $ xcode-select --install
   ```
2. Execute `git clone`.
   ```
   $ cd && git clone https://github.com/takahiroaoki/dotfiles.git
   ```
3. Use the setup script as bootstrap.
   ```
   $ sh ./dotfiles/scripts/setup ${profile}
   ```
4. Set environment variables if you use AI Agent via WebAPI.
   ```
   # Mac for example
   $ echo 'export GEMINI_API_KEY=YOUR_API_KEY' >> ~/.zshrc
   $ echo 'export ANTHROPIC_API_KEY=YOUR_API_KEY' >> ~/.zshrc
   $ echo 'export OPENAI_API_KEY=YOUR_API_KEY' >> ~/.zshrc
   ```
   NOTES:
   - When using `agent_workspace_*` in `lima` VM on Mac, the variables are provided via `ssh_agent_workspace` function defined in `~/.zshrc`.
   - When using `codespaces`, the variables can be set via GitHub's "Codespace user secrets".
5. Execute `source ~/.zshrc` on Mac or `source ~/.bashrc` on Linux etc.
