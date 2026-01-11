> [!WARNING]
> **SPOILERS AHEAD!** This should probably go without saying as you're reading a walkthrough, but the rest of this article contains spoilers. If you'd rather have a crack at the puzzles yourself before reading this, you should [check out the repo yourself](https://github.com/seintpl/osintquiz).

---

### Step 2

No image on this step, just a text clue:

> Yes, we were coming back from Paris, but it is not the city of love that we stayed in. Our previous stop, during our journey, was a little island, which you will find, if you head southwest. This island was the witness of a British steamship being wrecked 130 years ago (the exact day of the anniversary was in September 2024, but what are a few months when you’re talking about more than a hundred years). The story ended well, but it was frightening. I wish that we could spend more of our summer days there. Did you know that a couple of years ago they found a new species of snail on that island? That’s amazing! Can you find its latin name?
> 
> The Latin name of the snail, written in lowercase, without a space (like this: *snailusrapidus*), is the answer. Turn the words into an MD5 hash to get to the next step.

130 years before September 2024 was 1894. Googling `september 1894 british steamship wrecked` gets us the name of the ship, and roughly where it sank:

![seint-ctf-2024-02-01](https://github.com/jules-lewis/osint-ctf/blob/main/src/img/seint-ctf-2024-02-01.jpg)
<br>&nbsp;

Googling `where was the dorunda wrecked?` leads us to the name of the island, and an image of the Dorunda itself:

![seint-ctf-2024-02-02](https://github.com/jules-lewis/osint-ctf/blob/main/src/img/seint-ctf-2024-02-02.jpg)
_Credit: [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:StateLibQld_1_107236_Dorunda_(ship)_docked_at_Port_Said,_Egypt.jpg)_
<br>&nbsp;

The image description gives us the location:

> 2,977 GRT passenger and cargo liner Dorunda at Port Said, Egypt. Wm Denny & Bros of Dumbarton, Scotland built her in 1875 for MacNeill & Denny of Glasgow. Gray & Dawes bought her in 1885 but sold her later that same year to British India Associated Steamers. On 27 September 1894 she was wrecked on the Berlangas near Peniche, Portugal and beached.

It turns out Berlangas is a typo, as I found out when I Googled `new species of snail Berlangas`. This leads to a Wikipedia article on [Berlengas](https://en.wikipedia.org/wiki/Berlengas), which confirms that a new species of snail was discovered there in 2015. The relevant footnote links to [a paper describing the discovery](https://natuurtijdschriften.nl/pub/644134/BAST2015079001006.pdf), complete with an image of the snail:

![seint-ctf-2024-02-03](https://github.com/jules-lewis/osint-ctf/blob/main/src/img/seint-ctf-2024-02-03.jpg)
<br>&nbsp;

Plugging `oestophorabarrelsi` into CyberChef gets us on to Step 3!

---

[Previous](https://github.com/jules-lewis/osint-ctf/wiki/The-Seint's-2024-CTF-%E2%80%90-Part-1) | [Next](https://github.com/jules-lewis/osint-ctf/wiki/The-Seint's-2024-CTF-%E2%80%90-Part-3)

---