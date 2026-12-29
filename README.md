# Run your marketing out of one folder

I'm Tyler Bloomingdale. I've been tattooing for over 20 years and I've never written a line of code. This is the setup I use to run my marketing with AI, with my private stuff taken out so you can fill in yours.

It doesn't design tattoos. It handles my website, videos, posts and numbers, so I can tattoo.

I'm not selling a course, and I'm not promising you results. I'm building mine right now, and I've already made plenty of mistakes with it. The checks in here come from those. They're all in [WHAT-WENT-WRONG.md](WHAT-WENT-WRONG.md), so you don't have to make the same ones.

## Set it up
Do these in order. Don't start with the helpers.

**1. Make your own copy.** Make a free account at github.com and come back here. Press **Use this template**, then **Create a new repository**. Give it a name, choose **Private**, and create it. Now you've got your own folder with all these files in it, and nobody else can see it.

Don't see that button? Press **Code**, then **Download ZIP**, and unzip it. Make a new private repository, press **Add file**, then **Upload files**, and drag in everything that's inside the unzipped folder. Then press **Commit changes**.

**2. Fill in the plan.** Paste prompt 1 from [PROMPTS.md](PROMPTS.md) into Claude or ChatGPT and let it interview you. Then open PLAN.md in your copy and press the pencil. Select everything that's in there, delete it, paste in what it gave you, and press **Commit changes**. That just means save. If you paste under the old text instead, you'll have two plans.

**3. Fill in the rules.** Same thing with prompt 2 and RULES.md.

**4. Look at what's already connected.** Before you go any further, open your AI's settings and see what it can get into. Disconnect any email, calendar or account it shouldn't use for this. A rule isn't a lock. AI reads your rules and mostly follows them. Mostly. If something would really hurt you, don't just write a rule about it, take the access away. Start anything you do connect as read-only if it lets you.

**5. Let your AI read the folder.** In Claude or ChatGPT, open Settings and look for Connectors, Apps or Plugins, whatever yours calls it. Pick GitHub, and give it this one repository, not all of them. If GitHub isn't there, your plan may not include it. That's fine. Paste PLAN, RULES and AGENTS at the top of each new chat.
- The regular chat can **read** your folder. It can't save to it. You paste the changes in, like you did in step 2.
- Claude Code and ChatGPT's Codex can **change** files for you. Wait until you're comfortable with the first way.
- After you change a file, tell the AI to read it again, or press **Sync** if yours has that button. Otherwise it could be working off the old one.

**6. Test it before you trust it.** Paste prompt 3. It tries to get your AI to break your own rules. Fix whatever it gets wrong before you give it real work.

**7. Give it one job.** Something small and real, like your Instagram bio. That's prompt 4. If it's off, say what's wrong and fix that part. Don't start over.

**8. Write down what goes wrong** in [MISTAKES.md](MISTAKES.md). What happened, why, and what stops it next time.

**9. Add one helper, after a week or so.** Each file in [helpers](helpers) is one job. It needs an AI that can run scheduled tasks, and it can only check what it can get into, so each file says what to connect. If yours can't run on a schedule, paste the job in yourself once a week. Start with the [daily check](helpers/daily-check.md), because all it does is look. Watch its first run yourself. The [manager](helpers/manager.md) comes last.

## What's in here
| File | What it's for |
|---|---|
| [PLAN.md](PLAN.md) | The one place that's always right |
| [RULES.md](RULES.md) | What your AI can do, can't do, and has to ask about |
| [MISTAKES.md](MISTAKES.md) | So the same thing doesn't happen twice |
| [WORK.md](WORK.md) | What's an idea, what's approved, what's really live |
| [PROMPTS.md](PROMPTS.md) | What to type |
| [AGENTS.md](AGENTS.md) and [CLAUDE.md](CLAUDE.md) | What the AI reads first. Leave these alone at the start |
| [helpers](helpers) | One job per file |
| [WHAT-WENT-WRONG.md](WHAT-WENT-WRONG.md) | My mistakes, and the check that came from each one |
| [CREDITS.md](CREDITS.md) | Tools I use that other people made |

## What it costs
GitHub has a free plan, and private folders are included. I pay for Buffer, which posts my videos, and for my website on Wix. You don't need either one to start. Check what your AI plan includes before you count on scheduled jobs.

## Keep these out of the folder
Passwords, keys, card numbers, your clients' names, phone numbers and emails, and anybody's medical information. That goes for private folders too. GitHub remembers every version, so deleting it later doesn't make it gone.

You can copy this and change it for your own business. If you want to see how I use it, or you want a tattoo, I'm at [TylerBloomingdaleTattoo.com](https://www.tylerbloomingdaletattoo.com).
