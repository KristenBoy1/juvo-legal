# Juvo Legal for Gemini CLI

This extension adds the Juvo Legal connector to Gemini CLI. With it, Gemini reads Estonian and EU law from the official publishers: the text of a section or article as it stands today or on a day you name, a check of the citations in a draft, the versions a section has had, and Estonian court decisions: each numbered point marked as the facts, a party's position, the lower court's view or the court's own reasoning, with the resolution, and lists of decisions by court, period or cited provision. Every result links to the official publisher, Riigi Teataja or the EU Publications Office.

## Install

```
gemini extensions install https://github.com/KristenBoy1/juvo-legal
```

Then run `/mcp auth juvo-legal` in Gemini CLI. Juvo Legal's own page opens and asks for your key. Your firm's administrator makes the key, or you make one yourself after signing up at https://mcp.juvolegal.com/signup.

## What it sends

The tools take short inputs only: an act and a section, citations, a day, or a search topic of at most 300 characters. No tool takes a document, a conversation or a file. Your documents stay in your own session.

## What it is not

It gives the text of the law, not legal advice. Court decisions are Estonian decisions as Riigi Teataja publishes them, with personal names hidden; the collection does not yet hold every published decision. A lawyer confirms a decision with real consequences.

## More

How to connect other assistants: https://mcp.juvolegal.com/en/connect/
Support: info@juvolegal.com
Privacy: https://mcp.juvolegal.com/en/privacy/
Terms: https://mcp.juvolegal.com/en/terms/

## Licence

Apache License 2.0 (`LICENSE`), copyright JVO Holdings OÜ. The licence covers the files of this extension. It gives no right to the names Juvo and Juvo Legal or their logos, and the Juvo Legal service is used under its own terms (`NOTICE`).
