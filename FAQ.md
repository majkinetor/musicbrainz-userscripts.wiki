# FAQ

## Should I use the standalone userscripts or String Theory?

Use String Theory. The bundle is small, you install one userscript instead of a dozen, and you can still turn each script on or off from the userscript manager's menu (see [#693](https://github.com/majkinetor/musicbrainz-userscripts/issues/693)).

The standalone userscripts aren't going away, because development happens in them, so you can rely on them too. They mostly make sense if you only want one or two of them.

## What other userscripts do I need alongside String Theory?

Generally none. The days of userscript fragmentation are over. If something would be useful to many editors, request it as a String Theory feature rather than installing yet another userscript. There's a good chance I'll add it.

## How is this made?

String Theory is developed in the open on GitHub. I design the features and the architecture, a team of AI agents writes the code, and we write the specifications together. A number of community members help with suggestions and testing.

The project has hundreds of detailed issues and discussions, a large suite of automated tests, continuous integration, and automation at every level. You may even get to chat with my bots on the issues (be nice).

## How does it compare to Harmony?

String Theory covers most of what Harmony does, and a lot more. The main difference is that String Theory runs on your own machine, so it isn't affected by Harmony's regional limitations or server outages.

The String Theory way to do what you'd do in Harmony: on a supported platform's album page, First Contact sends the release to Mission Control, which consolidates it across every other platform it can find. Adding the consolidated release opens the MusicBrainz release editor, where Apollo Editor matches the artists and recordings automatically. When you save, you're back in Mission Control to finish the rest.

Harmony's Spotify support is better. Spotify's API needs a developer subscription, which String Theory can't use. That rarely matters in practice: String Theory still covers most Spotify use, and what's missing is release consolidation in Mission Control.

The two also work together. [Falcon complements Harmony](https://github.com/majkinetor/musicbrainz-userscripts/blob/main/userscripts/falcon/README.md#from-harmony), and First Contact can send platform releases to it.

## How do I report an issue?

Open an [issue on GitHub](https://github.com/majkinetor/musicbrainz-userscripts/issues/new). Every script's config window has a **Log** tab: turn **debug** on, reproduce the problem, then **⧉ Copy** the log. It comes out as Markdown, ready to paste into the issue.

To discuss rather than report, use [GitHub discussions](https://github.com/majkinetor/musicbrainz-userscripts/discussions) and the [String Theory thread](https://community.metabrainz.org/t/string-theory-and-other-majkinetor-scripts/815740/18) on the MusicBrainz forum.

## What else should I know?

Read the [documentation](https://github.com/majkinetor/musicbrainz-userscripts/releases/latest/download/String_Theory.pdf). String Theory has a huge number of features. Tooltips explain almost everything, and right-click does something in many places. If you think you need something, String Theory probably already has it.

