# Source: https://proximate.tawk.help/article/create

[All Categories](https://proximate.tawk.help/)

[Advance Integrations (Hooks)](https://proximate.tawk.help/category/advanced-integrations)

See a notification by your mouse pointer when background tasks need your attention

3

Advance Integrations (Hooks)

Last Update 13 分钟前

[Setting up an Advanced Integration (custom hooks)](https://proximate.tawk.help/article/setting-up-an-advanced-integration-custom-hooks) [See a notification by your mouse pointer when background tasks need your attention](https://proximate.tawk.help/article/create) [Troubleshooting Advanced Integrations](https://proximate.tawk.help/article/troubleshooting-advanced-integrations)

# See a notification by your mouse pointer when background tasks need your attention

Examples for common apps

![](https://proximate.tawk.help/_nuxt/img/default-profile.9f62b9f.svg)

Ian Spector

Last Update 13 分钟前

Claude Code CLI

**Creating the integration in Proximate**

1\. With Proximate running, open the **menu** from the menu bar, dock, or task bar, then select **Settings**...

2\. On the sidebar, select the **Notifications tab**. Make sure the switch on the sidebar is enabled, then select **Advanced Integrations** on the far-right of the tab bar.

3\. Click **Add New**.

4\. Enter a display name for the integration. In this case, we'll just call it Claude Code CLI.

5\. Select the icon you want to see when Claude Code CLI needs your attention. We'll pick the Claude Code CLI option in the icon library for this example, but you can pick any other option on-screen.

6\. Click **Create**.

**Wiring the integration into Claude Code**

Now let's make Claude Code fire a Proximate notification when it finishes a task. Claude Code can run a command on its **Stop** event, which fires whenever Claude finishes responding. 

 

1\. Copy the **Success** command from your integration card again (you'll paste it in a moment). 

 

2\. Open Claude Code's settings file in your editor. For all your projects, that's:

To limit notifications with that icon to one project, use the .claude/settings.json file in that project's folder instead.

 

3\. Add a **Stop** hook that runs your Proximate command. If the file is empty, paste this whole block; replace the example ID with your own:

**Note the quoting:** inside settings.json, the double quotes around the proximate:// URL must be written as \\". The easiest approach is to paste the block above, then swap in your ID, rather than typing it by hand.

If your settings.json already has a "hooks" section, add "Stop" alongside the events already there instead of replacing the whole object.

4\. **Save** the file. In Claude Code, type /hooks to confirm your new **Stop** hook is listed. 
 
5. **Test it end to end:** ask Claude Code to do any small task. When it finishes, a green Claude Code badge should appear by your cursor — no terminal-watching required.

Was this article helpful?

 ![](https://proximate.tawk.help/_nuxt/img/thumbs-up.21f43a5.svg)![](https://proximate.tawk.help/_nuxt/img/thumbs-down.a07b968.svg) 

0 out of 0 liked this article