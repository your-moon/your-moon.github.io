# How Good Engineers Write

*On reading Julia Evans, Dan Luu, and Robert Nystrom.*

In my [first post about building a programming language](https://your-moon.github.io/s1-1-interpreter/), I wrote that it took me three years to understand how "Hello World" ends up on the screen.

There's one thing I left out.

Here's the line from my own version of Hello World. I wrote it in Mon, a language I built with Mongolian keywords. «Өдрийн мэнд» means "Good day".

```
мөр_хэвлэх("Өдрийн мэнд");
```

When I finished typing this line I could already see «Өдрийн мэнд» on my screen.

I hadn't even run the program yet.

Of course I could see it. I was the one who typed it. But if you asked me to explain what happened from the moment I pressed the first key until I saw the letter `Ө` in my editor, I'd have to go and read quite a few things again.

What does this have to do with writing?

Well, I wanted to write about three engineers whose blogs and books I really enjoy reading. I went back to one of Julia Evans's posts and immediately realized I'd skipped half of my own question.

## Julia

If I asked you what happens when you type `ls` in a terminal, where would you start?

I'd probably start with the shell. It has to find the `ls` executable somewhere, create a process, run it, and so on.

I've already pressed Enter.

Julia Evans is [still on the letter `l`](https://jvns.ca/blog/2022/07/20/pseudoterminals/).

She was working on a terminal that ran inside a browser and wanted to know what the browser and the server were sending each other. So she logged the bytes going in both directions. Here's the very beginning of her log.

```
sent: "l"
recv: "l"
```

Why did it send me back my own `l`?

In her terminal, that's how the browser knows it should display the letter. If the connection is slow enough, you can actually sit there waiting for the letter you just typed to come back from another computer.

Now go back to her very first sentence.

> I’ve been confused about what’s going on with terminals for a long time.

How often do you get to read something like that from the person who's about to explain it to you?

I think if I were writing the same post, I'd have waited until I understood how the whole thing worked. Then I'd have drawn a picture of a terminal, a pseudoterminal and a shell, connected them with arrows and explained what each one does.

I know myself well enough to know I'd have spent quite a bit of time on those arrows.

And I might have completely forgotten to mention that at one point I didn't even know who was displaying the `l`. Which, for me, was the most interesting part of the whole explanation.

## Dan

Okay, let's get rid of the network. How long does it take for a letter to appear in a terminal on your own computer?

Dan Luu had a feeling that the computers he used as a kid responded faster than the ones he was using years later. I think a lot of us have had this feeling. I can imagine spending a whole evening arguing about why this happens without ever checking whether it actually does.

He carried a high-speed camera around for a few months and [measured it](https://danluu.com/input-lag/).

Here are a few rows from his table.

| Computer | Time |
| --- | ---: |
| Apple IIe (1983) | 30&nbsp;ms |
| MacBook Pro (2014) | 100&nbsp;ms |
| Packet around the world | 190&nbsp;ms |
| PowerSpec G405 (Windows, 2017) | 200&nbsp;ms |

Read the third one again.

That's how long it took a packet to go from New York through Tokyo and London and back to New York. Dan put it in there for comparison.

I love that it's in the table. Exactly where it belongs, sorted by latency.

Of course, the first thing I want to know is what was running on that last computer. If you open the full table you'll find the same machine running Linux twice, once at 170 ms and once at 90 ms with a 60 Hz display. Then there's another computer he tried at four different refresh rates.

By now I'm wondering how far down you have to press a key before it registers. And how would you even measure that?

Well, [he wrote about keyboards too](https://danluu.com/keyboard-latency/).

One thing that surprised me is that Dan and Julia started blogging seriously in the same month. By the end of 2017 they'd written [roughly the same number of words](https://danluu.com/writing-non-advice/). Julia had written about ten times as many posts.

Of course I found out about this while reading Dan's post about writing. Even when he's explaining how differently two people write, he's gone and measured it.

## Bob

I've already recommended Robert Nystrom's *Crafting Interpreters* on this blog. I went back to see [what I'd written about it](https://your-moon.github.io/s1-1-interpreter/#the-book-crafting-interpreters).

> It's easy for readers to follow, it's full of hand-drawn diagrams, and — rare for a technical book — it's genuinely *fun* to read.

"Easy to follow."

I went on to explain what you build in each half of the book. I completely forgot to mention one of the things that made it so easy to follow.

Somewhere in the [introduction](https://craftinginterpreters.com/introduction.html) there's a small example of how the code in the book is laid out. This is the part I want you to look at.

```
lox/Scanner.java
in scanToken()
replace 1 line
```

If you've ever followed a programming tutorial you probably know why I'm so happy about these three lines.

Where do I put this function?

Am I supposed to delete the one we wrote earlier?

Or was I supposed to have created another file somewhere?

And of course you go back and read the whole thing again because you're pretty sure you missed something. Sometimes you did. Sometimes the author just forgot to tell you.

Now imagine doing this for a whole programming language. Twice. Once in Java and once in C.

Bob even has you write code he knows perfectly well you're going to delete later. Why would he do that?

Because in the meantime you want to run the thing and see if it works.

I don't think I would've appreciated how important that was before I tried building [Cecile](https://your-moon.github.io/s1-1-interpreter/). At the time I was a second-year student. I had no work experience and was looking for something interesting to build so I'd have something to show when I applied for a job. I barely knew the difference between a compiler and an interpreter.

Had somebody handed me the entire source code of a working interpreter then, I honestly wouldn't have known where to start.

## So what makes them good writers?

I was going to say they explain complicated things in a way that's easy to understand.

Which is more or less what I wrote about Robert's book the first time. And it still doesn't explain much.

I think what I like about all three of them is how much time they're willing to spend on the exact part I'd have skipped.

I'd have started explaining `ls` after I pressed Enter. I'd have happily given you my opinion on why computers are getting slower. And once my interpreter worked, I'd have shown you the code I ended up with.

Actually, [that's exactly what I did](https://your-moon.github.io/s1-1-interpreter/#does-it-actually-run-heres-cecile-working).

I showed you a guessing game I wrote in Cecile. You enter a number and if it's smaller than the number the computer picked, it prints this.

```
too low
```

The first time it printed those two words I just sat there grinning.

But how much of Cecile did I have to write before I could run *anything*? What was the very first program I got it to run?

Those are probably the first two questions I'd have asked as a second-year student.

Somehow I forgot to write about it.
