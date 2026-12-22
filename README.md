# NotePlan Themes & Stuff

Two [NotePlan](https://noteplan.co/) themes inspired by Claude’s warm neutrals and terracotta accents. Both use Avenir Next for notes and Menlo for code. Switch between light and dark without changing the markup in your notes.

| Claude NP Light | Claude NP Dark |
| :---: | :---: |
| [![Light theme with colored tasks and highlights on ivory](screenshots/claude-np-light.png)](screenshots/claude-np-light.png) | [![Dark theme with colored tasks and highlights on charcoal](screenshots/claude-np-dark.png)](screenshots/claude-np-dark.png) |
| [Download Light JSON](https://github.com/jumkamp/NotePlan-Themes-Stuff/raw/refs/heads/main/themes/Claude%20NP%20Light.json) | [Download Dark JSON](https://github.com/jumkamp/NotePlan-Themes-Stuff/raw/refs/heads/main/themes/Claude%20NP%20Dark.json) |

## Installation on macOS

1. Download one or both JSON files above. If your browser displays the JSON, save it with the `.json` extension.
2. Open NotePlan’s settings and select **Themes**.
3. Click **Import Theme…**, choose the downloaded file and select the imported theme. Repeat for the other file if you want both.

See [NotePlan’s theme guide](https://help.noteplan.co/article/44-customize-themes) for customization and font settings.

## Try it in a note

Paste these examples into NotePlan. Move the cursor off a formatted line to see the text without its inline delimiters.

```text
? Who will review the draft?
! Submit by Friday
// Discussed with the team
-- A shorter introduction would help

* [ ] ~ Waiting for feedback
* [ ] // Review together

**Bold**, *italic*, ***bold italic***, ~underlined~ and ~~struck through~~
#Project @Team
==Default highlight==
:6:Blue text:6: and =4=green highlight=4=
=33=Highlight the entire line=33=
```

The four line prefixes mark questions, important notes, discussions and insights. Inside an open task, `~` adds a blue background and `//` adds a green one. Both themes also style completed, canceled and scheduled tasks, three priority levels and work in progress.

## Color shortcuts

Replace `x` with your text. Numbers repeat on both sides. Letter shortcuts end with `::` for text or `==` for highlights. Double the opening color code for a full-width highlight.

| Color | Text | Inline highlight | Full-width highlight |
| --- | --- | --- | --- |
| Red | `:0:x:0:` or `:r:x::` | `=0=x=0=` or `=r=x==` | `=00=x=00=` or `=rr=x==` |
| Purple | `:1:x:1:` or `:p:x::` | `=1=x=1=` or `=p=x==` | `=11=x=11=` or `=pp=x==` |
| Cyan | `:2:x:2:` or `:c:x::` | `=2=x=2=` or `=c=x==` | `=22=x=22=` or `=cc=x==` |
| Yellow | `:3:x:3:` or `:y:x::` | `=3=x=3=` or `=y=x==` | `=33=x=33=` or `=yy=x==` |
| Green | `:4:x:4:` or `:g:x::` | `=4=x=4=` or `=g=x==` | `=44=x=44=` or `=gg=x==` |
| Orange | `:5:x:5:` or `:o:x::` | `=5=x=5=` or `=o=x==` | `=55=x=55=` or `=oo=x==` |
| Blue | `:6:x:6:` | `=6=x=6=` | `=66=x=66=` |
| Pink | `:7:x:7:` or `:pk:x::` | `=7=x=7=` or `=pk=x==` | `=77=x=77=` or `=pkpk=x==` |

## License

Created by [Julian Mühlenkamp (jumkamp)](https://github.com/jumkamp). Released under the [MIT License](LICENSE).

Independent community themes, unaffiliated with Anthropic or NotePlan.
