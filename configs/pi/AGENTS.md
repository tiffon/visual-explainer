Use the canonical `visual-explainer` skill from `plugins/visual-explainer/`.

For Pi, prefer `pi install git:github.com/nicobailon/visual-explainer` or install a local checkout with `pi install ./visual-explainer`. The package metadata points to `./plugins/visual-explainer` for the skill and `./plugins/visual-explainer/commands` for prompts.

Do not keep the old manual installer copies alongside a package install. If you previously used `install-pi.sh`, remove `~/.pi/agent/skills/visual-explainer` and the copied `~/.pi/agent/prompts/{diff-review,fact-check,generate-slides,generate-visual-plan,generate-web-diagram,plan-review,project-recap}.md` files before relying on the package.

Activate with `$visual-explainer` or slash commands such as `/diff-review`, `/plan-review`, `/generate-web-diagram`, and `/generate-slides` after restarting Pi. Generated pages go to `~/.agent/diagrams/` and should be opened in a browser when possible.

Command templates are convenience prompts; the skill itself is the source of behavior.
