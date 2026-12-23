> **This marketplace has moved to [mayhong1/skills](https://github.com/mayhong1/skills).** New versions are only released there. If you installed from here, run `/plugin marketplace remove mayhong1-plugins`, then `/plugin marketplace add mayhong1/skills`, and install the plugin again.

# gather-sources

A Claude plugin with one skill, `gather-sources`. Give it your research question, the gaps in what you know, and your existing notes. It searches for new sources (scholarly papers, old trade-press pages, feed items) that answer those gaps, skips what your notes already hold, and returns a list. Each source comes with a one-line reason and the gap it answers. It finds sources; it does not read them or write notes.

Version 0.1.0. First release; it has not yet been run against a live search.

## Install

**Claude Code**

```
/plugin marketplace add mayhong1/gather-sources-marketplace
/plugin install gather-sources@mayhong1-plugins
```

**Cowork**

Customize, Plugins, Add marketplace, then enter `mayhong1/gather-sources-marketplace`.

## Use

Ask in your own words, for example: "Find more sources for these gaps", and give it your question, a numbered list of gaps, and your notes (or say you have none). It asks for anything missing.

## What you supply

- **Your question, your gaps and your notes.** Plain text or files; the skill asks where they are.
- **A search method.** The skill works best with three small command-line scripts: `openalex.py` (scholarly works), `rss.py` (any RSS or Atom feed you give it) and `lantern.py` (Media History Digital Library trade-press pages). They are not in this plugin, and they need Python 3. If you are in the Coding for Media Studies course, they come with your course repository. If you do not have them, the skill says so and uses whatever search tool your session has, marking each line `(not script-verified)`.
- **An OpenAlex key, possibly.** OpenAlex limits free searches. If you hit the limit (a `429` error), get a free key at openalex.org.

## What it cannot do

- It does not read the sources, summarize them, check their claims, or write notes.
- It does not download PDFs or get past paywalls.
- It cannot tell you a source is good, only why it might help. Without the scripts, nothing it lists is verified.
- `lantern.py` covers film and media history only; the skill skips it for other topics. It never guesses a feed address.
- It does not look at any folder of readings you mark off limits.

## License

MIT. See [LICENSE](LICENSE).
