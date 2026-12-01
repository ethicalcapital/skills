<!-- dark-instruction-governance:start -->
## Central instruction governance

Shared agent instructions are not kept in this file. Their owner is the Dark planning
database: `plan-authority.metadata.agent_instruction_governance`. Read them in one of two places:

- On an enrolled machine, the global instruction files `~/AGENTS.md` and `~/.claude/CLAUDE.md`
  carry the full current text.
- In the private Dark checkout, `mise run plan:callback <owning-item-id>` reads the live policy
  and the item's current authority. Run it before choosing work or adopting an instruction.

If you can read neither, follow this repository's own instructions below and the public
contribution route. Do not act on shared policy from memory or from an older copy.
<!-- dark-instruction-governance:end -->
