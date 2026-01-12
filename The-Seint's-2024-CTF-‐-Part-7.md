> [!WARNING]
> **SPOILERS AHEAD!** This should probably go without saying as you're reading a walkthrough, but the rest of this article contains spoilers. If you'd rather have a crack at the puzzles yourself before reading this, you should [check out the repo yourself](https://github.com/seintpl/osintquiz).

---

### Step 7

We're back to a simple text clue, and a puzzle that can be solved with some careful searching:

> I just remembered something interesting, while I was thinking about my next location, let's see if you can figure it out... When the steamship got stuck near Berlengas, Portugal, another type of transport was very dear to some of my ancestors. I might still have some old photographs about their journey somewhere... But I digress! What I wanted to let you know, is that for 94 years, with some small breaks, this city was very important transport wise! After 94 years, it was not a part of this whole adventure anymore. The only thing keeping its memories are the buildings where the adventure used to end. The architect who designed the building was actually sent by the newly formed German empire for study, but he became the man who created this historically important building.
> 
> If you find this name, remove spaces and convert it to lower case and then make MD5 hash of it, you will unlock the next part of the journey!

I'm afraid to say that this took a fair number of searches before I hit on an answer that fit all the clues.

We know we're starting in the 1890's because of the reference to [[Step 2|The Seint's 2024 CTF ‐ Part 2]]. The modes of transport quickly narrowed down to rail because commercial flight would not be around for a while, and airships didn't last 94 years. We know we're looking for a building where an adventurous journey on this mode of transport used to end. We also have some clues about the architect.

After several iterations, the following search got me what I needed: `terminus designed by german architect in 1890s`.

This got me to Sirceki railway station in Istanbul, where the Orient Express used to end its journey. And the station's architect was August Jasmund.

![seint-ctf-2024-07-01](https://github.com/jules-lewis/osint-ctf/blob/main/src/img/seint-ctf-2024-07-01.jpg)
<br>Credit: [The terminus of the Orient Express in Constantinople (Istanbul) around 1918, by Sébah & Joaillier](https://commons.wikimedia.org/wiki/File:Sirkeci-gari-sebah-and-joaillier.jpg) (Public domain).

### AI struggles with this one.

Having solved the puzzle, I decide to see how the popular chatbots would get on. In each case, I helped out by removing the first half of the clue, the ‘digression', and including the only valuable information that comes out of understanding the digression. Here's the prompt I came up with:

> _PROMPT_ <br>
> I would like you to solve the following puzzle. Think step by step: <br>
> What I wanted to let you know, is that (from the 1890's and) for 94 years, with some small breaks, this city was very important transport wise! After 94 years, it was not a part of this whole adventure anymore. The only thing keeping its memories are the buildings where the adventure used to end. The architect who designed the building was actually sent by the newly formed German empire for study, but he became the man who created this historically important building. 

Here are the responses I got:

| LLM | Result |
|---|---|
| Google Gemini 2.0 Flash Thinking Experimental | “Based on the clues provided, the city you are referring to is Berlin, and the historically important building is the Anhalter Bahnhof (Anhalter Station).” The tool correctly identified the architect of this building as Franz Heinrich Schwechten. |
| Claude 3.5 Sonnet | “This puzzle appears to be describing the Haydarpaşa Terminal in Istanbul and its role in the Orient Express railway line.” Right city, right railway line, but wrong station. It gave the architects as Otto Ritter and Helmut Conu |
| Perplexity | “The building mentioned is likely the Reichstag, designed by Paul Wallot and completed in 1894 … While the Reichstag itself wasn't directly related to the transport system, it symbolizes the period of German unification and modernization that coincided with the development of Berlin's transport infrastructure.” |
| OpenAI ChatGPT | This description seems to match Helsinki Central Railway Station in Finland … The station was designed by Eliel Saarinen, a Finnish architect who studied abroad and had connections to Germany.” |                                                                                                                      |

Oddly, Claude insisted _Haydarpaşa Terminal_ was the eastern terminus of the Orient Express, but in fact you could only get to it by crossing the Bosphorus from Sirkeci Station.

Thinking about my own reasoning, I tried to improve the prompt by focusing on the word in The Seint's clue that made the difference in identifying the correct railway line: “adventure“. The Orient Express definitely conjures up a sense of adventure, featuring in so much of European culture through the 20th century.

Simply adding the following into each model got them to the correct result:

> _PROMPT_ <br>
> This is not correct, but focusing on the word adventure may improve your answer

In **each** case, prompting on that specific word was enough to get to the right answer, which probably explains why there's such a lively industry around prompt engineering!

Anyway, we have _August Jasmund_, which gets us our hash for Step 8.

---

[Previous](https://github.com/jules-lewis/osint-ctf/wiki/The-Seint's-2024-CTF-%E2%80%90-Part-6) | [Next](https://github.com/jules-lewis/osint-ctf/wiki/The-Seint's-2024-CTF-%E2%80%90-Part-8)

---