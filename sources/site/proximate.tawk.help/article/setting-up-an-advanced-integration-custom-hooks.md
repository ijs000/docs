# Source: https://proximate.tawk.help/article/setting-up-an-advanced-integration-custom-hooks

[All Categories](https://proximate.tawk.help/)

[Advance Integrations (Hooks)](https://proximate.tawk.help/category/advanced-integrations)

Setting up an Advanced Integration (custom hooks)

3

Advance Integrations (Hooks)

Last Update 13 minuten geleden

[Setting up an Advanced Integration (custom hooks)](https://proximate.tawk.help/article/setting-up-an-advanced-integration-custom-hooks) [See a notification by your mouse pointer when background tasks need your attention](https://proximate.tawk.help/article/create) [Troubleshooting Advanced Integrations](https://proximate.tawk.help/article/troubleshooting-advanced-integrations)

# Setting up an Advanced Integration (custom hooks)

Advanced Integrations let any script, CLI tool, or automation show a notification icon by your cursor. Here's how to set one up.

![](https://proximate.tawk.help/_nuxt/img/default-profile.9f62b9f.svg)

Ian Spector

Last Update één uur geleden

![](https://tawk.link/670c0b414304e3196ad10f75/kb/attachments/VFNMcwD9sl.png)

Proximate watches the apps you choose and surfaces their notifications right next to your cursor. But some of the things you wait on or want to be notified about don't have an app to watch — a command-line tool, a build script, an AI coding agent running in your terminal. **Advanced Integrations** (we also call them _hooks_ or _custom hooks_) close that gap: any script or tool that can open a link can light up a badge by your cursor when it finishes. 
 

**Who is this for? 
**Advanced integrations are designed for developers and those who are comfortable working in a terminal at the command line. 

 

**Creating the integration in Proximate 
** 

1\. Click the **Proximate** icon in the menu bar, dock, or system tray, then click **Settings…** 

 

2\. In the left sidebar, click **Notifications** (🔔).

 

3\. At the top of the Notifications panel, click the **Advanced Integrations** tab on the right, then click **Add Integration.** 

![](https://tawk.link/670c0b414304e3196ad10f75/kb/attachments/HT5wtcVnOj.png)

 

4\. Give your integration a **Display name.** This will only appear in Proximate's settings later so you can identify it. 

5\. Choose an **icon** you would like to see when this integration triggers a notification. You can select an icon from our library, show a circle with 2 alphanumeric characters of your choice, or you can upload your own icon.

At the top of the Library tab, you'll see a grid of icons for many common tools (Claude Code, Docker, FFmpeg, pytest, and more), and at the bottom, there are also common icons to select from. You can customize the colors of these icons by clicking on them.

![](https://tawk.link/670c0b414304e3196ad10f75/kb/attachments/OfU28GBhUg.png)

As an alternative to the icons in the Library, you can use a circle with 2 characters inside, or upload your own icon (PNG, JPG, SVG, ICNS, or ICO).

![](https://tawk.link/670c0b414304e3196ad10f75/kb/attachments/5nuQeCFnMu.png)

![](https://tawk.link/670c0b414304e3196ad10f75/kb/attachments/zzTjH3SAaf.png)

 
6\. Click the **Create** button. _The button stays disabled until you've entered a name and chosen an icon._

 

Your new integration now appears on the Advanced Integrations tab, showing four **hook commands** that are ready to copy-and-paste into the tool you want to integrate. Below is an example with Claude Code CLI:

![](https://tawk.link/670c0b414304e3196ad10f75/kb/attachments/ay9bwXJ_xX.png)

**What do these four hooks do?**

Each hook is a command that, when triggered by your integrated tool, displays the icon you selected earlier by your mouse pointer. The icon behaves like other app icon notification in Proximate. 

 

Depending on your needs, you can trigger different hooks to indicate different status notifications from your integrated tool. 

![](https://tawk.link/670c0b414304e3196ad10f75/kb/attachments/ZTlZbXHo_r.png)

 

 

The first hook in the list ("Standard") is flexible and conveys no additional status information. The other hooks display status as a colored dot in the lower-right corner of the icon. For example, if you only want to be notified about errors, just use the Error hook.

 

**Important: Keep your hook private** 
Each hook command contains a unique private ID. This ID is effectively a password: anything on your computer that knows it can display an icon with it through Proximate. We intentionally truncate the hook commands when they appear such that the unique IDs are not visible on screen. The full, correct command with the ID is copied to your clipboard when you click on it or the "Copy" button.

![](https://tawk.link/670c0b414304e3196ad10f75/kb/attachments/IlV7l9Okw_.png)

 

A few things worth knowing:

 

- **Don't commit hook commands to a public repository** or paste them where others can see them. 
 
- The risk is limited — a hook command can only show a badge. It can't read your data, change your settings, or run code.
 
- Proximate ignores commands from any ID it doesn't recognize, and limits each integration to **10 signals per minute** so a runaway loop can't spam you. If this value is too low for your particular workflow, please open a support ticket.
 
- If an ID is ever exposed, just hit **Rotate key** and the hooks for that integration will be regenerated with new IDs. You will need to update your integration to reflect the new commands.

Advanced integrations are a new and exciting feature for Proximate. If you encounter any difficulties working with them or have questions or feedback for our team, please open a support ticket or contact [support@getproximate.app](mailto:support@getproximate.app).

Was this article helpful?

 ![](https://proximate.tawk.help/_nuxt/img/thumbs-up.21f43a5.svg)![](https://proximate.tawk.help/_nuxt/img/thumbs-down.a07b968.svg) 

0 out of 0 liked this article