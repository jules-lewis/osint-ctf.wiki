> [!WARNING]
> **SPOILERS AHEAD!** This should probably go without saying as you're reading a walkthrough, but the rest of this article contains spoilers. If you'd rather have a crack at the puzzles yourself before reading this, you should [check out the repo yourself](https://github.com/seintpl/osintquiz).

---

### Step 9

We've reached the final puzzle of the series, and we're back to simple text:

> It's December now and we are all back home from our adventures around the world. How did I know that even my friends are home? They sent me an invitation to meet for a nice winter cup of hot coffee. The meeting place was of course not sent directly. That would be too easy. Instead, they sent me a short message, which contained just a couple of words and said that our meeting point would be the place: `only.sector.deduced`. Where can that be? Can you help me?
> 
> Find the building there and the year that building was built. The hash of the year and the city name written in lowercase (like this: `1900london`) is the answer.
Hopefully, most people now recognise that three words connected by dots as a geographical reference means we're turning to [What3Words](https://what3words.com/only.sector.deduced).

This gets us to this modern building in Warsaw, adjacent to the historic boundary of the Warsaw Ghetto:

![seint-ctf-2024-09-01](https://github.com/jules-lewis/osint-ctf/blob/main/src/img/seint-ctf-2024-09-01.jpg)
<br>&nbsp;

A search on the address shows the development is referred to as [Park Place 3](https://parkplace3.com.pl/). The English version of this site appears to be broken, but the site can be translated well enough by my browser. This then reveals the information we're after on one of the tiles:

![seint-ctf-2024-09-02](https://github.com/jules-lewis/osint-ctf/blob/main/src/img/seint-ctf-2024-09-02.jpg)
<br>&nbsp;

There now follows a bit of trial and error, because there are three potential years. You will get there much quicker if you're following the instructions and not putting the city before the year, like I did!

And, with that feeling of anticlimax I get at the end of all CTF's, I'm rewarded with _The Seint's_ token and realise I'm at the end of the journey:

![seint-ctf-2024-09-03](https://github.com/jules-lewis/osint-ctf/blob/main/src/img/seint-ctf-2024-09-03.jpg)
<br>&nbsp;

---

[Previous](https://github.com/jules-lewis/osint-ctf/wiki/The-Seint's-2024-CTF-%E2%80%90-Part-8)

---