# Claude Team Access

The lab has a Claude Teams subscription. Claude is an AI assistant that can help with writing, coding, data analysis, literature review, and more.

To join the lab's team plan, use this invite link: [Request Access to Claude Teams](https://claude.ai/join/org#p_TA9fESEMsrQkiZV3pJFQ). You'll need to sign up for a Claude account (or link your existing one) and your request will be approved by the team admin. The above link expires 10/29/2026. If the link has expired, ask Dan for a new one and update this page.

## Installation.

There are two main options: running the Claude Code harness in your terminal, or running it through a separate chatbox extension. To install into your terminal, run the following command:

```curl -fsSL https://claude.ai/install.sh | bash ```

Occasionally, I have found that you may need to uninstall and reinstall the harness to get access to new models. If you installed it into your terminal with the command above, you can uninstall with this command: 

```npm uninstall -g @anthropic-ai/claude-code ```

Reinstalling with the `curl` command and logging in should then give you access to those new models. More information can be found on [this tutorial page](https://academy.claude.com/courses/claude-code-101/installing-claude-code) from Anthropic.


## Usage limits

Standard seats come with a usage limit. When you hit it, your account should switch over to the lab's usage credits so you can keep working (credits are capped per person per month). If it doesn't switch, and you get a message that you've hit your limit and Claude won't accept prompts, let Dan know and he'll fix it.

If you find yourself hitting the limit regularly, ask Dan to upgrade you to a premium seat. That's usually cheaper for the lab than running through credits every month, and you shouldn't ration a tool that's helping your research. Premium seats also come with access to other models (with their own, separate quotas), so if you hit a dead end with one, try another.

For guidelines on using generative AI responsibly and effectively in research, see the [GenAI](https://levensteinlab.github.io/Lab-Handbook/Resources/gen_ai/) page.


## Usage limits

Standard seats come with a usage limit. When you hit it, your account should switch over to the lab's usage credits so you can keep working (credits are capped per person per month). If it doesn't switch, and you get a message that you've hit your limit and Claude won't accept prompts, let Dan know and he'll fix it.

If you find yourself hitting the limit regularly, ask Dan to upgrade you to a premium seat. That's usually cheaper for the lab than running through credits every month, and you shouldn't ration a tool that's helping your research. Premium seats also come with access to other models (with their own, separate quotas), so if you hit a dead end with one, try another.

## Shared skills

Skills are reusable instructions that teach Claude how to do a specific task the way you want it done. Anyone in the lab can share a skill they've built to our Claude organization, and everyone else can then find and install it from the skill search in Claude. For example, the lab has a plotting-style skill that makes, restyles, and arranges figure panels to match a consistent style, which can save a lot of time in Illustrator before a poster deadline.

If you build a skill that would save your labmates time, please share it to the organization and post in Slack so people know it exists. And before you build one from scratch, check whether someone already has.

