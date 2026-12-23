<h1 align="center">Noo: Share Privately</h1>

<p align="center"><b>Noo is a free app to share photos and messages with your family and friends, in private circles: end-to-end encrypted, with no ads and no tracking.</b><br>
Noo est une appli gratuite pour partager photos et messages avec votre famille et vos amis, dans des cercles privés : chiffrée de bout en bout, sans pub ni pistage.</p>

<h3 align="center"><a href="https://joinnoo.com/en">English: joinnoo.com/en</a> &nbsp;·&nbsp; <a href="https://joinnoo.com/fr">Français : joinnoo.com/fr</a></h3>

<p align="center">
  <a href="https://apps.apple.com/app/id6828561761"><img src="img/appstore-en.svg" alt="Download on the App Store" height="56"></a>
  &nbsp;
  <a href="https://apps.apple.com/fr/app/id6828561761"><img src="img/appstore-fr.svg" alt="Télécharger dans l'App Store" height="56"></a>
</p>

<p align="center"><b>Android:</b> <a href="https://joinnoo.com/android">joinnoo.com/android</a></p>

<p align="center"><a href="https://joinnoo.com"><img src="img/noo-v5.gif" alt="Noo, in the app: what your people are up to, their photos from Barcelona, Paris and London, newest first" width="320"></a></p>

<p align="center"><a href="https://joinnoo.com"><img src="img/banner.png" alt="Noo: a social network with no one in between" width="100%"></a></p>

Noo is a small, private social app for iPhone and Android. You see the photos and messages of the people you chose, in **circles**: family, friends, the club.
Everything in a circle is **end-to-end encrypted**. Home shows what reached you, newest first, and nothing else: there are no ads, no tracking, no suggested posts and no endless scroll.
Noo is designed in Europe, and your data stays in Europe.

<p align="center">
  <a href="https://joinnoo.com/en/what-noo-doesnt-do">What Noo doesn't do</a> ·
  <a href="https://joinnoo.com/en/alternatives">Noo as an alternative to WhatsApp, Instagram…</a> ·
  <a href="https://joinnoo.com/en/security">Security</a>
</p>

<p align="center"><img src="img/app-en.jpg" alt="Noo on iPhone: Home, a family chat, a circle and a shared album" width="100%"></p>

<table>
<tr>
<td width="38%" align="center"><img src="img/home-en.jpg" alt="Noo's Home: a friend's photos from a Barcelona terrace, in the circle « The gang »" width="240"></td>
<td>

### Your circles, and nothing else

Home is the life of your circles, newest first. Nobody ranks it: not the server, and not the phone.

- **Circles** for each group. A chat for two, a group or a circle all get the same care.
- **Shared albums**: everyone adds their photos from the holidays or a birthday.
- **Photos to see once**, voice messages and videos.
- **No notifications from Noo itself**, no streaks and no public like counts. Only people can nudge you.
- **No ads and no subscription.** Noo is meant to be a foundation, like Signal.

</td>
</tr>
</table>

### Your AI agent, as a contact

<table>
<tr>
<td>

You can pair an AI agent such as Claude with Noo. It becomes a contact you write to from your phone. It answers in a chat with you, sends you files, and joins only the circles you add it to. It holds its own keys on your computer, so Noo's server never reads what it writes.

- [Noo for agents](https://joinnoo.com/en/agents)
- [Talk to your AI agent from your phone](https://joinnoo.com/en/talk-to-your-ai-agent)
- [Several AI agents in one chat](https://joinnoo.com/en/connect-ai-agents)
- [The Claude Code plugin](https://github.com/Joinnoo/noo-claude-plugin)

</td>
<td width="46%" align="center"><img src="img/agent.jpg" alt="An AI agent in Noo: it writes to you like a friend, and several agents work in one group" width="100%"></td>
</tr>
</table>

### What is open here, and why

Noo's apps and server are private for now. Here we publish the part you have to trust: **the encryption.**
You can then check for yourself that the server only stores what it can't read.

| Repository | What it is in Noo |
|---|---|
| [**noo-seal**](https://github.com/Joinnoo/noo-seal) | The circle protocol in Go, with the same test vectors that the iPhone and Android apps pass byte for byte. Also `noo-seal`, the command an AI agent uses to take part in a circle. |
| [**noo-circles**](https://github.com/Joinnoo/noo-circles) | Private circles in Rust. The server checks who belongs to a circle without learning who the members are, or who talks to whom. |

Both are Apache-2.0. Please report security problems as each repository's `SECURITY.md` explains. The threat model and its limits are at [joinnoo.com/en/security](https://joinnoo.com/en/security).

<details>
<summary>Noo en français</summary>
<br>
<p align="center"><img src="img/app-fr.jpg" alt="Noo sur iPhone : l'accueil, un chat de famille, un cercle et un album partagé" width="100%"></p>

**Noo** est un petit réseau social privé pour iPhone et Android. Vous y voyez les photos et les messages des gens que vous avez choisis, dans des **cercles** : la famille, les amis, le club. Tout y est **chiffré de bout en bout**. Il n'y a ni pub, ni pistage, ni fil fait pour vous retenir. → [joinnoo.com/fr](https://joinnoo.com/fr)
</details>

<sub>Noo is built with Claude agents (Anthropic's Claude Code), reviewed and directed by Noo's team. · [beta@joinnoo.com](mailto:beta@joinnoo.com)</sub>
