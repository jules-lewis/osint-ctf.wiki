> [!WARNING]
> **SPOILERS AHEAD!** This should probably go without saying as you're reading a walkthrough, but the rest of this article contains spoilers. If you'd rather have a crack at the puzzles yourself before reading this, you should [check out the repo yourself](https://github.com/seintpl/osintquiz).

---

### Step 4

Sometimes, you can take the simplest route to a result. Here’s the clue for Step 4:

> The music was playing in the background. The kind of music that gives you energy while looking for all these places all over the world. The lyrics were in Spanish, but as I could understand some basic words, they were saying: “Let's go on a trip to look for magical sounds”. What a wonderful phrase for our quest! Let’s look for the magical sounds in the country the song tells about. This country's largest city’s website has a long history, as well as the telephone number for their office. The number has changed over the years, but can you find the telephone number of the municipality from 2010? 
> 
> Make a hash of the number (written with pattern: XXX-XXXX, like: 123-4567) to uncover the next step.

Let’s start with the song. If the lyrics were in Spanish, then “Let’s go on a trip…” must be an English translation. Thankfully, Google Translate has improved tremendously over the years, so that going from one language to another and back doesn’t (usually) result in gibberish:

![seint-ctf-2024-04-01](https://github.com/jules-lewis/osint-ctf/blob/main/src/img/seint-ctf-2024-04-01.jpg)
<br>&nbsp;

Now let’s try searching for those lyrics. Simply searching `lyrics Vamos de viaje para buscar sonidos mágicos` results in several links to the lyrics of _Ecuador_ by German DJ Sash! I’m going to save you a click and say that it isn’t a patch on _Encore Une Fois_.

Googling the largest city in Ecuador leads us to _Guayaquil_, the nation’s economic capital and main port. However, it’s not the official capital city, which is _Quito_. This feels like The Seint’s way of reminding OSINT practitioners that every word in a puzzle or investigation can be important.

Now we simply Google `Guayaquil website`, which leads us to [https://www.guayaquil.gob.ec/](https://www.guayaquil.gob.ec/). Of course, we need to know how the site looked in 2010, so we’re off to the Wayback Machine. It’s easy to assume that everyone knows how to use [archive.org](https://archive.org), but just in case you need a refresher, here’s how you get to the 2010 version of this particular site.

### Basic Use of the Wayback Machine

Navigate to [archive.org](https://archive.org), and enter the website you’re looking for:

![seint-ctf-2024-04-02](https://github.com/jules-lewis/osint-ctf/blob/main/src/img/seint-ctf-2024-04-02.jpg)
<br>&nbsp;

If there are any snapshots in the archive, they will be displayed chronologically. Here we can see that there are snapshots of Guayaquil’s official website going back to 2010:

![seint-ctf-2024-04-03](https://github.com/jules-lewis/osint-ctf/blob/main/src/img/seint-ctf-2024-04-03.jpg)
<br>&nbsp;

Clicking on the year we’re interested in gives us a calendar showing which days there are snapshots for. If you hover over a day, you can see a list of the snapshots that exist. In this example it’s only one, but there can be several snapshots per day:

![seint-ctf-2024-04-04](https://github.com/jules-lewis/osint-ctf/blob/main/src/img/seint-ctf-2024-04-04.jpg)
<br>&nbsp;

Clicking on a snapshot opens it in a frame with navigation controls so you can easily step back and forth through the archive. However, you can also remove the frame if you want to see the site more or less as it appeared at the time (bearing in mind that [link rot](https://en.wikipedia.org/wiki/Link_rot) means that sites can’t always render images and other details).

![seint-ctf-2024-04-05](https://github.com/jules-lewis/osint-ctf/blob/main/src/img/seint-ctf-2024-04-05.jpg)
<br>&nbsp;

Contact details are generally found in the footer of websites, and this was still true back in 2010…

![seint-ctf-2024-04-06](https://github.com/jules-lewis/osint-ctf/blob/main/src/img/seint-ctf-2024-04-06.jpg)
<br>&nbsp;

And we have our answer, so we’re off to Step 5!

---

[Previous](https://github.com/jules-lewis/osint-ctf/wiki/The-Seint's-2024-CTF-%E2%80%90-Part-3) | [Next](https://github.com/jules-lewis/osint-ctf/wiki/The-Seint's-2024-CTF-%E2%80%90-Part-5)

---