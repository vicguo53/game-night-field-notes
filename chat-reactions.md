---
title: "Keeping a shrug intact in group chat"
---

[Game Night Field Notes](./)　/　01

# Test a reaction in three places

A player types a shrug, the preview shows both arms, and the final post loses one. The useful question is **where did the text first change?** A screenshot alone cannot tell you.

## Make a control pair

Copy the two lines below into a plain-text note. The first face has symmetrical brackets. The second has characters that can have a special meaning in formatted text.

~~~text
Ready (・ω・)
Maybe ¯\_(ツ)_/¯
~~~

Now check three copies. Record the letters around the face as well. Markdown can treat an underscore differently when a word touches it.

| Copy | What to inspect | If it changed here |
| --- | --- | --- |
| Plain-text note | Count the two arms and the two underscores | Check the source, keyboard substitutions and pasted characters |
| Preview of the private post | Look for missing punctuation or italic eyes | Compare ordinary text with a code span |
| Text copied back from the sent message | Paste into a second plain-text note | Separate a display issue from a changed string |

## A small parser test

These are three **inputs**. In a CommonMark-style editor, try each one on a line by itself.

~~~text
¯\_(ツ)_/¯
`¯\_(ツ)_/¯`
¯\\\_(ツ)\_/¯
~~~

The first backslash in line one can escape the underscore. That accounts for the missing arm. Line two encloses the whole face in a code span. In line three, a pair of backslashes gives one visible backslash. A third protects the first underscore, and a final backslash protects the other underscore.

Both fixes depend on the editor. Extra slashes can appear literally in a plain-text nickname field. Save the original and the formatted spelling separately.

## A reusable reaction card

Try a second expression from [KaomojiBox](https://kaomojibox.com/) and write down which version survived the round trip. Include the meaning in words so the reply still makes sense if a glyph is missing.

~~~text
Meaning      Ready to join
Plain text   Ready (・ω・)
Sent text    Ready (・ω・)
Checked in   Private group chat
Fallback     Ready to join
~~~

For the exact syntax, compare the CommonMark sections on [backslash escapes](https://spec.commonmark.org/0.31.2/#backslash-escapes) and [code spans](https://spec.commonmark.org/0.31.2/#code-spans).

[Next field note · Reward reports](reward-reports.md)
