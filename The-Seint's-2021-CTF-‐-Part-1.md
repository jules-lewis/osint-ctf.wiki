> [!WARNING]
> **SPOILERS AHEAD!** This should probably go without saying as you're reading a walkthrough, but the rest of this article contains spoilers. If you'd rather have a crack at the puzzles yourself before reading this, you should [check out the repo yourself](https://github.com/seintpl/osintquiz).

---

### Getting to the start line

So what have we got, then?

Initially, we have a password-protected ZIP file (_rabbit.zip_), which we're told contains an archive of puzzles. The Seint tells us that progression at every stage is by providing an MD5 hash. This is not unusual in OSINT puzzles: each stage of @Sector035's puzzles is completed by sending a correct hash to a specific email address. I like to use [CyberChef](https://gchq.github.io/CyberChef/#recipe=MD5()) for hashing, as it includes lots of other useful conversion tools. 

> [!TIP]
> **FILE HYGIENE.** Just be careful with ZIP files downloaded from the internet. Hopefully you don't need telling to virus check archives and their contents. (Not suggesting there's anything wrong with The Seint's files, but it's a good habit to get into.)

Our first clue, then is:

`To start, just use the hash of the word "rabbit" (without quotes) to uncover the first level task.`

And as you might guess, you're prompted for a password to extract the ZIP:

![seint-ctf-2021-01-01](https://github.com/jules-lewis/osint-ctf/blob/main/src/img/seint-ctf-2021-01-01.jpg)

Putting our clue to good use, we create an MD5 hash on the word `rabbit` and use that as a password, Success, we're in!

_Note: Hashing is case sensitive; the hash of 'rabbit', 'Rabbit', and 'RABBIT' are all different._

---

### Step 1 - Photo geolocation and a walk in Google Maps

Unzipping Step 1 gives us five files, including a second ZIP (step2.zip). The remaining files include an image, and some text files:

``` text
step1.jpg
step1.text
step1 - hint.txt
step1 - hint 2.txt
```

Let's see if we can do without the hints... Here's the image:

![seint-ctf-2021-01-02](https://github.com/jules-lewis/osint-ctf/blob/main/src/img/seint-ctf-2021-01-02.jpg)
<br>&nbsp;

And `step1.txt` reads:

> The building in the attached picture is in the centre of an European country. Right next to it, a little to the east, there is a bus stop with five buses stopping there. But we will take a 10-minute walk. A couple of friends were supposed to meet in a café/restaurant which is approximately 10-minutes walk away from this bus stop. They were supposed to start walking in a direction set by the road on which the bus stop is and then they would finally find the café. Each of them found the place with the right name, but they didn’t meet. When you find out a reason for that, the name of the café is the answer.

So now the OSINT begins!

The first step in identifying a building from a photo (unless you have local knowledge), is to use reverse image search. There are lots of tools for achieving this, but rather than try each one individually, I prefer to use a 'meta' tool that submits an image to more than one search engine. Currently I am using the [Search by Image Chrome Extension by Armin Sebastian](https://chromewebstore.google.com/detail/search-by-image/cnojnbdhbhnkbcieeekonklommdnndci).

The consensus across the various search sites is that this is a photo of the Axel Towers in Copenhagen. So it's off to Google Maps to try and follow the rest of the instructions.

'Walking' east from Axel Towers on Vesterbrogade, we do indeed come to a bus stop, that looks like it might be served by five buses:

![seint-ctf-2021-01-03](https://github.com/jules-lewis/osint-ctf/blob/main/src/img/seint-ctf-2021-01-03.jpg)
<br>&nbsp;

It is now suggested that two people found their way to a café about ten minutes walk away, but although they both arrived at a café 'with the right name' they did not meet. From my experience, Google Maps reckons most of us can walk a mile (1.5km) in 20 minutes, so 10 minutes walk in either direction could be around 800 metres. So I started looking in these areas (roughly):

![seint-ctf-2021-01-04](https://github.com/jules-lewis/osint-ctf/blob/main/src/img/seint-ctf-2021-01-04.jpg)
<br>&nbsp;

So, here's where a bit of patience come in, but it soon pays off with the answer. After about two cups of (real) coffee while (virtually) looking for two cafés with the same name, we finally get our answer:

![seint-ctf-2021-01-05](https://github.com/jules-lewis/osint-ctf/blob/main/src/img/seint-ctf-2021-01-05.jpg)

From @Sector035's quizzes, I've got into the habit of converting everything to lower case before hashing, and The Seint actually confirms he wants us to do this in one of his hints.

So now we have a working hash, and it's on to Step 2!

---

[Next](https://github.com/jules-lewis/osint-ctf/wiki/The-Seint's-2021-CTF-%E2%80%90-Part-2)

---