---
title: "Assist"
id: "assist"
---

Assist is the voice assistant built into Home Assistant.
In the app, you can type or say a request, such as "Turn off the kitchen lights", and read the answer as a conversation.
To set up Assist and open it from your phone, see [Assist on Android](https://www.home-assistant.io/voice_control/android/) and [Assist on Apple devices](https://www.home-assistant.io/voice_control/apple/) in the Home Assistant documentation.

## Formatted answers <span class='beta'>BETA</span>

Answers can contain formatting written in [Markdown](https://commonmark.org/help/), such as `**kitchen**` to write kitchen in bold.
Answers from AI conversation agents often do.
These agents use a large language model, such as ChatGPT or Gemini, to answer your request.
The app shows the formatting instead of the symbols.

![Android](/assets/android.svg) The Android app shows:

- Bold, italics, and code.
- Headings.
- Numbered and bulleted lists, also inside each other.
- Quotes.
- Links. Only web links, which start with `http://` or `https://`, open when you select them. An image is shown as a link to the image.
- Tables. A table that is wider than the answer scrolls sideways. A table with more than 10 columns, or with more than 300 cells in one answer, is shown as one line per row.
- Icons from [Material Design Icons](https://pictogrammers.com/library/mdi/), written as in the Home Assistant [Markdown card](https://www.home-assistant.io/dashboards/markdown/), such as `<ha-icon icon="mdi:lightbulb"></ha-icon>`.

Your own requests and error messages are shown as plain text.

![Screenshot of an Assist answer on Android with a heading, a link, lists, a table, and icons](/assets/android/assist_markdown.png)

:::note ![iOS](/assets/iOS.svg)
On iOS, Assist shows bold, italics, code, and links.
Other formatting, such as lists and tables, is shown as written.
:::

To get formatted answers from an AI conversation agent, ask for them in the agent's instructions.
For example: "Answer in Markdown. Use bold for the key facts, a list for several items, and a table for comparisons."
