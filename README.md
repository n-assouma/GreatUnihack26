# Open Stack Advisor
 
An agent skill that helps new developers find open-source tools for their projects, inside the AI tool they already use. 
 
## Why I built this
 
I'm a new developer and I learn with AI every day. When I ask what to use for a project, I keep hearing the same few names.
 
MLH's Season Census found that 75% of respondents use AI to learn technical skills, more than YouTube (71%) or online courses (59%). AI learners were also about a third more likely to use Firebase and Supabase, which suggests the AI's suggestions shape the stack people end up with. ([MLH blog](https://blog.mlh.com/the-data-is-in-ai-is-how-developers-learn-now-28p4))
 
I wanted community-built tools to show up in those answers too.
 
## What it does
 
Say you ask your assistant "Should I use Firebase for my student app?". With the skill installed, it looks up open-source backends in a list of about 55 tools and suggests one, for example Supabase or Appwrite. It tells you the licence, how hard it is to self-host, and the pros and cons. If Firebase really is the better choice for what you're building, it says so.
 
## Add your tool
 
Anyone can add a tool to the list with a pull request. See [CONTRIBUTING.md](CONTRIBUTING.md).
 
## Hacktoberfest 2026
 
I built this at my university's Hacktoberfest 2026 hack day. The theme was "AI belongs to everyone".
 
## Install
 
The skill uses the open [Agent Skills](https://agentskills.io) format, so any compatible harness can load it.
 
```bash
git clone https://github.com/n-assouma/open-stack-advisor.git
```
 
Then copy `skills/open-stack-advisor/` into your harness's skills folder, for example `~/.claude/skills/` for Claude Code.
 
## Licence
 
[MIT](LICENSE)
 
