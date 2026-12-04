## Skills for working with AI

**[Peer](https://github.com/andykear/Peer)**\
Peer makes Claude act like an experienced colleague you can use as a sounding board, so you can work through ideas and
problems without the frustrating AI habits of echoing you back, flattering you, agreeing too easily and shotgunning
lists at you. It holds its view when you push back without a reason, and changes it when you give one.

## FileMaker AI, Skills, & Research

**[ADK-prompts-that-work](https://github.com/andykear/ADK-prompts-that-work)**\
Measured prompts for Claris ADK on existing FileMaker files, tested against planted problems, with the full bench.

**[FileMaker Second Opinion](https://github.com/andykear/FileMaker-second-opinion)**\
A reasoning skill, not a knowledge file. It makes the model challenge its own first answer on exactly the problems where the common FileMaker solution works in a demo and fails silently in production, and it forces a proper read of Claris Help, Notes and platform sections included, before any behaviour claim is made. Built and refined against production work. New, and the piece the rest of this page stacks under.

**[FileMaker AI Vocabulary](https://github.com/andykear/FileMaker-AI-vocabulary)**\
Every FileMaker 26 function and script step in ~7,000 tokens, so an AI stops inventing things that don't exist. The cheapest way to make any model better at FileMaker.

**---XML---**\
From FileMaker 26.1.1 onwards we have the Claris Agentic Development Kit (ADK), which makes the XML route largely
redundant. These remain for specialised use and for files on FileMaker 26.0 and earlier.

**[Clockwork Inspector](https://github.com/andykear/FileMaker-XML-inspector-open-source)** (SaXML)\
Drop in a Save as XML export. Unreferenced fields tiered by confidence, broken references, script call tree, relationship graph drawn from the real TO geometry, layout wireframes, and a diff between two versions down to the calculation line.
Every check is documented, so the findings are defensible in front of a client.

**[XML Scrubber](https://github.com/andykear/FileMaker-XML-scrubber)** (SaXML + others)\
Strips API keys, passwords and internal hostnames out of FileMaker XML before you hand it to an AI tool.

**[Script XML Skill](https://github.com/andykear/FileMaker-XMLsnippet-Claude-Skill)** (XMSS, XMSC, XMFN)\
The full script step ID dictionary, plus the hidden paste-handler rules that decide whether your XML survives the trip into FileMaker.

**[Layout XML Skill](https://github.com/andykear/FileMaker-XMLsnippet-Layout-Claude-Skill)** (XML2)\
All 18 layout object types mapped, every flag decoded, element order confirmed against native output. Verified across 45+ layouts in 10 production files.

**[Field, Table & Value List Definitions](https://github.com/andykear/FileMaker-XML-field-definitions)** (XMFD, XMTB, XMVL)\
Field, table and value list definition XML — auto-enter, validation, storage, calculation options, and the three value list source arms — verified down to the individual option level.


**---Research / Specialist---**

**[FileMaker XML bit-flags](https://github.com/andykear/FileMaker-XML-bit-flags)** (SaXML)\
Reverse-engineered specification of the packed <Options> numbers (bitflags) in FileMaker's Save as XML export.

**[FileMaker AI Grammar](https://github.com/andykear/FileMaker-AI-grammar)**\
Every calculation's behaviour measured against real FileMaker Pro. Catches the silent traps that your AI may get wrong.

**Verified, not guessed**

Every finding here is marked so you know exactly how sure I am:
✓ round-trip tested · ◎ observed in native exports · ○ inferred

All CC BY 4.0.

Andrew Kear · Claris Partner · Claris MVP · [clockworkct.co.uk](https://clockworkct.co.uk)
