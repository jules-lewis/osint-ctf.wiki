> [!WARNING]
> **SPOILERS AHEAD!** This should probably go without saying as you're reading a walkthrough, but the rest of this article contains spoilers. If you'd rather have a crack at the puzzles yourself before reading this, you should [check out the repo yourself](https://github.com/seintpl/osintquiz).

---

### Step 6

We're back to a simple text clue, and a puzzle that can be solved with some careful searching:

> But let's not hang around too long in city jungles, because there is so much more to explore! The next stop seems to be a country that is known for its animals, especially a collection of unique primates. There are also five bird families unique to this country, and roaming the lands once, was a very special big bird. The latin name of this bird will give you the answer to unlock the next question. 
> 
> Take this latin name, remove the spaces and convert it to lower case, and give the MD5 hash to continue.

Let's try a search engine other than Google for a change. Entering `country with five unique bird families` into DuckDuckGo, it becomes fairly apparent that Madagascar is the country referred to in the clue:

![seint-ctf-2024-06-01](https://github.com/jules-lewis/osint-ctf/blob/main/src/img/seint-ctf-2024-06-01.jpg)
<br>&nbsp;

Simply searching for `big bird Madagascar` very quickly led me to the Elephant Bird, with the latin name kindly provided (_aepyornis maximus_):

![seint-ctf-2024-06-02](https://github.com/jules-lewis/osint-ctf/blob/main/src/img/seint-ctf-2024-06-02.jpg)
<br>&nbsp;

But before we head off to CyberChef, could we have solved this any other way?

### OSINT with AI

> [!NOTE]
> **Disclaimer.** I wrote this walkthrough in early 2025; AI tools have become vastly more capable since then.

Completing the puzzle manually involved understanding what was important in the clue The Seint gave us, turning it into a usable search term, then looking through the results for what stood out (parsing, essentially). However, we now have any number of chatbots claiming to be able to process written commands semantically, and output meaningful responses. Let's see if we needed to do any searching at all.

[Perplexity](https://www.perplexity.ai/) is one of my favourites of the free tools, partly because it has access to search. I decided not to break the clue down, and just gave it to Perplexity 'as is'. I included the 'step by step' instruction, as experience and research have shown that this can improve responses (['chain of thought' prompting](https://arxiv.org/abs/2201.11903)):

> PROMPT
>  
> I would like you to solve the following puzzle. Think step by step:
> 
> But let's not hang around too long in city jungles, because there is so much more to explore! The next stop seems to be a country that is known for its animals, especially a collection of unique primates. There are also five bird families unique to this country, and roaming the lands once, was a very special big bird. The latin name of this bird will give you the answer to unlock the next question. 
> 
> Take this latin name, remove the spaces and convert it to lower case, and give the MD5 hash to continue.

I was pleasantly surprised by the output:

> To solve this puzzle, let's break it down step by step:
> 
> The country described is Madagascar. It's known for its unique primates, especially lemurs.
> 
> Madagascar is home to four endemic families of birds (mesites, ground-rollers, asities, and Bernieridae ‘warblers'), plus two additional families (vangas and cuckoo-rollers) that occur only on Madagascar and the nearby Comoros Islands.
> 
> The "very special big bird" that once roamed Madagascar is likely referring to the extinct elephant bird, specifically the largest species, Aepyornis maximus.
> 
> The Latin name we need is Aepyornis maximus.
> 
> Removing spaces and converting to lowercase: aepyornismaximus
> 
> Now we need to generate the MD5 hash of "aepyornismaximus".
> 
> The MD5 hash of "aepyornismaximus" is: e70970e674f5d6fd6aafd3b0607e6c62
> 
> This MD5 hash is the answer to unlock the next question.

Unfortunately, `e709...` is not the correct hash, but everything up to that point has been spot on. Large language models only predict output tokens, and can’t be expected to generate correct MD5 hashes. However, if you didn’t have access to CyberChef, maybe you could write some code to generate the hash. Could Perplexity help with this?

> PROMPT
>  
> The hash was incorrect. Could you generate some python code that I could run to generate the MD5 hash for "aepyornismaximus"?

> Certainly! Below is a Python code snippet that you can use to generate the MD5 hash for the string "aepyornismaximus":

``` Python
import hashlib

# The string to hash
text = "aepyornismaximus"

# Generate the MD5 hash
md5_hash = hashlib.md5(text.encode()).hexdigest()

# Print the result
print("MD5 Hash:", md5_hash)
```

I pasted this code into a Google Colab, ran it, and it gave me the correct answer:

![seint-ctf-2024-06-03](https://github.com/jules-lewis/osint-ctf/blob/main/src/img/seint-ctf-2024-06-03.jpg)
<br>&nbsp;

### ChatGPT enters the ring!

Just for kicks, I ran the above prompts in Google Gemini and Claude Sonnet, and got very similar responses. They correctly identified the bird, got the latin name, converted it to lower case, removed the space, then made up a hash. On a second prompt, they both provided working Python code to generate the correct hash.

Finally, I tried the first prompt in ChatGPT, and noticed something unusual in the response:

![seint-ctf-2024-06-04](https://github.com/jules-lewis/osint-ctf/blob/main/src/img/seint-ctf-2024-06-04.jpg)
<br>&nbsp;

This is actually the correct hash, so I wondered what would happen if I clicked on the little View analysis link next to the output:

![seint-ctf-2024-06-05](https://github.com/jules-lewis/osint-ctf/blob/main/src/img/seint-ctf-2024-06-05.jpg)
<br>&nbsp;

To me, this is pretty astounding. The model reaches a point where it realises it need to compute a result, writes the necessary code, and executes it in its own context! I thought I had got used to the advances in AI tools, but this genuinely took me by surprise.

I am now wondering if it might be possible to have a chatbot write code that would solve the entirety of one of these CTFs??

That might be a job for another day, but in the meantime, we have what we need to open Step 7.

---

[Previous](https://github.com/jules-lewis/osint-ctf/wiki/The-Seint's-2024-CTF-%E2%80%90-Part-5) | [Next](https://github.com/jules-lewis/osint-ctf/wiki/The-Seint's-2024-CTF-%E2%80%90-Part-7)

---