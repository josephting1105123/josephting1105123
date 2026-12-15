<p align="center">
  <a href="https://entropicsoftwarelabs.com"><img src="assets/banner.svg" alt="Joseph Ting, Entropic Software Labs" width="100%"></a>
</p>

<p align="center">
  <a href="https://entropicsoftwarelabs.com"><img src="https://img.shields.io/badge/entropicsoftwarelabs.com-22C55E?style=flat-square&logo=googlechrome&logoColor=white" alt="Website"></a>
  <img src="https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white" alt="Kotlin">
  <img src="https://img.shields.io/badge/Jetpack_Compose-4285F4?style=flat-square&logo=jetpackcompose&logoColor=white" alt="Jetpack Compose">
  <img src="https://img.shields.io/badge/C%23_.NET-512BD4?style=flat-square&logo=dotnet&logoColor=white" alt="C# .NET">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js">
</p>

I design small tools under [Entropic Software Labs](https://entropicsoftwarelabs.com). Each one fixes one problem. None asks for an account, and most never touch a server.

<p align="center">
  <a href="https://josephting1105123.github.io/Card-Games/"><img src="https://img.shields.io/badge/Play_Card_Games-in_your_browser-22C55E?style=for-the-badge" alt="Play Card Games in your browser"></a>
  <a href="https://entropicsoftwarelabs.com/quick-vote/"><img src="https://img.shields.io/badge/Run_a_poll-Quick_Vote-0EA5E9?style=for-the-badge" alt="Run a poll with Quick Vote"></a>
  <a href="https://play.google.com/store/apps/details?id=com.EntropicSoftwareLab.ClipboardShare"><img src="https://img.shields.io/badge/OffBridge-Google_Play-34A853?style=for-the-badge&logo=googleplay&logoColor=white" alt="OffBridge on Google Play"></a>
</p>

**Shipped so far:** five tools, OffBridge on Google Play with a Windows installer, and Schedule through 20 public releases.

## Projects

<table>
<tr>
<td width="50%" valign="top">

<a href="https://github.com/josephting1105123/OffBridge"><img src="https://entropicsoftwarelabs.com/offbridge/assets/og-image.png" alt="OffBridge" width="100%"></a>

### [OffBridge](https://github.com/josephting1105123/OffBridge)
Files and clipboard between Android and Windows with **no router and no internet**.

QR pairing, then a Bluetooth LE control channel brings up a direct Wi-Fi link, working down a ladder of Wi-Fi Direct, network-specifier, SoftAP and hotspot fallbacks. AES-256-GCM under an ECDH-derived key. Two native Kotlin clients share one wire protocol, kept byte-identical by golden-vector tests.

`Android` `Windows` `BLE` `Wi-Fi Direct` `E2E encryption`

[**Google Play**](https://play.google.com/store/apps/details?id=com.EntropicSoftwareLab.ClipboardShare) · [**Windows installer**](https://github.com/josephting1105123/OffBridge/releases/latest/download/OffBridgeSetup.exe)

</td>
<td width="50%" valign="top">

<a href="https://github.com/josephting1105123/Schedule"><img src="https://entropicsoftwarelabs.com/assets/og/schedule-2.jpg" alt="Schedule" width="100%"></a>

### [Schedule](https://github.com/josephting1105123/Schedule)
A calendar for the calendars already on your phone.

Today, week and month views plus home-screen widgets. Edits go back to the same calendars. No account of its own, no internet permission.

`Android` `Jetpack Compose` `Widgets`

[**Download APK**](https://github.com/josephting1105123/Schedule/releases/latest/download/Schedule.apk)

</td>
</tr>
<tr>
<td width="50%" valign="top">

<a href="https://github.com/josephting1105123/Voting-App"><img src="https://entropicsoftwarelabs.com/assets/og/quick-vote.jpg" alt="Quick Vote" width="100%"></a>

### [Quick Vote](https://github.com/josephting1105123/Voting-App)
Real-time polls joined with a 6-digit PIN.

The admin admits voters and watches results update live. Node, Express and Socket.IO with all state in memory; rate limits and flood protection are covered by end-to-end tests.

`Node.js` `Socket.IO` `PWA`

[**Try it**](https://entropicsoftwarelabs.com/quick-vote/)

</td>
<td width="50%" valign="top">

<a href="https://github.com/josephting1105123/Card-Games"><img src="https://entropicsoftwarelabs.com/assets/og/card-games-2.jpg" alt="Card Games" width="100%"></a>

### [Card Games](https://github.com/josephting1105123/Card-Games)
Dou Di Zhu 斗地主, Big Two 锄大地, Blackjack and Texas Hold'em against bots.

An offline PWA with no build step and no dependencies. Seven bot strengths, measured over thousands of simulated deals, plus local and online multiplayer rooms.

`JavaScript` `PWA` `Game AI`

[**Play it in your browser**](https://josephting1105123.github.io/Card-Games/)

</td>
</tr>
<tr>
<td colspan="2" valign="top">

### [Spectrum+](https://github.com/josephting1105123/Spectrum-Plus)
An unofficial Android companion for Universiti Malaya's Moodle. Filters each course down to your own occurrence, so you see only your classes, posts and deadlines, and checks for changes in the background. The session token stays encrypted on the phone; there is no server in between.

`Android` `Moodle` `On-device` &nbsp; [**Download APK**](https://github.com/josephting1105123/Spectrum-Plus/releases/latest/download/Spectrum.apk)

</td>
</tr>
</table>

## How I build

I decide what each tool does and how it works, from the problem down to the UX. For OffBridge that meant the connection strategy: use the LAN when both devices share one, and otherwise go off-grid through SoftAP or a hotspot one of the devices already runs. Claude (Anthropic's model) designed the cryptography and protocol details, and writes and tests the code. I review it, test on real devices and ship.

<p align="center"><sub>More at <a href="https://entropicsoftwarelabs.com/projects/">entropicsoftwarelabs.com/projects</a> · Found a bug or want a feature? Open an issue on that tool's repo.</sub></p>
