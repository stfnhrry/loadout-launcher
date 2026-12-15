# Security

If you find a security problem in Loadout Launcher, please report it privately rather than in a public issue: on the
repository's **Security** tab, choose **Report a vulnerability**. Say what you found, how to reproduce it and which
version you used (Settings > Updates shows it). You will get an answer there, and the fix will be credited to you in the
changelog unless you would rather it was not.

Things worth reporting include anything that could let a web page, a Fab listing, a pack in an asset library or an AI
agent do more than the app allows: run a program, read or change files outside what the app shows, delete without the
confirmation, reach the Fab or Epic sign-in, or send data anywhere not listed in [PRIVACY.md](PRIVACY.md).

One limit is by design: the agent-access switches bound what an agent does through `loadout.exe` and its MCP server.
They are not a sandbox, and a program that already runs with your Windows account's rights can do what you can without
this app. A way for an agent that has only the app's commands to do more than they allow, or to change something
without it appearing under Agent activity, is worth reporting.

Only the latest release is fixed. The app has no servers of its own, so there is nothing to report about a website or an
account.
