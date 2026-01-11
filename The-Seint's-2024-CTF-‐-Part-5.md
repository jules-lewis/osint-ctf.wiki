> [!WARNING]
> **SPOILERS AHEAD!** This should probably go without saying as you're reading a walkthrough, but the rest of this article contains spoilers. If you'd rather have a crack at the puzzles yourself before reading this, you should [check out the repo yourself](https://github.com/seintpl/osintquiz).

---

### Step 5

Today’s puzzle was solved entirely with Google. Looking back, it’s a reminder of how easy it is to become dependent on certain tools to conduct OSINT. It might be a useful exercise in future (note to self) to try and solve a CTF without any use of Google at all; who knows, it might not always be there…

Anyway, we start of with a picture clue, and some text:

> That was a beautiful view of Ecuador and its rainforests. But sometimes you travel through not only a forest, but a real jungle. This time it is a city jungle. Can you guess what place this is? The **brown building with the car logo in the back** was repainted lately and now it has a new sign on the wall. 
> 
> To uncover the next step, find the writing on the bottom of the new logo sign on the building, make it lowercase and without a space, and make an MD5 hash out of it.

I’ve cropped and highlighted the clue image:

![seint-ctf-2024-05-01](https://github.com/jules-lewis/osint-ctf/blob/main/src/img/seint-ctf-2024-05-01.jpg)
<br>&nbsp;

The general vibe is Japanese and the writing seems to bear this out. The phone numbers on the advertising have a familiar format, so I searched for `japan area code 095`. The result showed that we are in Nagasaki.

Rather than click around, I let Google Lens have a go on the text on the brown building, which it managed to translate without any trouble, giving me _Mitsubishi Electric Gymnasium_. A quick visit to Google Maps confirmed that the building has indeed had a repaint:

![seint-ctf-2024-05-02](https://github.com/jules-lewis/osint-ctf/blob/main/src/img/seint-ctf-2024-05-02.jpg)
<br>&nbsp;

Unfortunately, I couldn’t read the new logo from this image, and had to stroll around in Street View until I had the view I needed:

![seint-ctf-2024-05-03](https://github.com/jules-lewis/osint-ctf/blob/main/src/img/seint-ctf-2024-05-03.jpg)
<br>&nbsp;

And could finally zoom in:

![seint-ctf-2024-05-04](https://github.com/jules-lewis/osint-ctf/blob/main/src/img/seint-ctf-2024-05-04.jpg)
<br>&nbsp;

This was just about readable enough for me to get the right hash out of CyberChef and move on to Step 6!

---

[Previous](https://github.com/jules-lewis/osint-ctf/wiki/The-Seint's-2024-CTF-%E2%80%90-Part-4) | [Next](https://github.com/jules-lewis/osint-ctf/wiki/The-Seint's-2024-CTF-%E2%80%90-Part-6)

---