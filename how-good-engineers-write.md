# How Good Engineers Write

*On reading Dan Luu, Julia Evans, and Robert Nystrom.*

Dan Luu and Julia Evans started blogging in earnest in the same month, September 2013. A few years in, they'd written about the same number of words. Julia had written roughly ten times as many posts.

I learned this from [a post Dan wrote about writing](https://danluu.com/writing-non-advice/). Of course Dan Luu gets a few paragraphs into an essay about how different writers have different styles and already has numbers for two of them.

Take their names off their blogs and I think I could tell you whose post I was reading within a paragraph. The third person I'd put in this little experiment is Robert Nystrom, who wrote *Crafting Interpreters*. With Bob there's a good chance I'd get it from a sentence in the margin.

I like reading all three of them enough that I'll happily read about something I have no use for. I've been trying to figure out why.

## Dan

Dan has a [post about how long it takes a letter to appear on the screen](https://danluu.com/input-lag/) after you press a key.

He had a suspicion that the computers he used as a kid felt faster than the ones he was using as an adult. I can imagine having this thought. I can even imagine writing a fairly long blog post about it, blaming several layers of software I know very little about.

Dan carried a high-speed camera around for a few months.

The first thing you get after the opening paragraph is a table. The Apple IIe from 1983 comes in at 30 milliseconds. A 2014 MacBook Pro takes 100. Further down, tucked in among the names of computers, is a very odd computer called “packet around the world”.

190 milliseconds. New York to Tokyo to London and back to New York.

There's a PC just below it at 200.

I love that he put it *in the table*. He could have saved it for the last line of the piece. It would have been a pretty good last line. Instead, there it is in its proper place, sorted by latency.

And once I've had my laugh I want to know why the same PC appears a few rows higher up, running Linux. Then I notice another machine appears four times, with four different monitor refresh rates. Wait, when does he start the clock? When the key starts moving? When it bottoms out? Now I'm in the appendix.

This happens to me a lot with Dan. Somewhere in the middle of reading about a question he had, I get quite particular about how I want it answered.

## Julia

Julia [pressed a key too](https://jvns.ca/blog/2022/07/20/pseudoterminals/).

She was working on a terminal that ran in a browser and wanted to know which bytes went back and forth between the browser and the server. So she logged them. She typed `ls`.

Here's the bit I like. She hadn't got to the `s` yet.

```
sent: "l"
recv: "l"
```

Yes, of course.

Hang on. Why did the server have to send the `l` back? I have the `l`. I'm the one who sent it.

In her setup, that's how the browser finds out it's supposed to draw an `l`. Which means that on a sufficiently bad connection you can sit there looking at an empty space while your own letter makes a trip to another computer and back.

I like how much Julia assumes I know. I know what a terminal is. I've used one for years. I know what `ls` does. I can be trusted to follow a conversation about bytes going over a WebSocket.

I may also have absolutely no idea who put the first letter of `ls` on my screen.

She's [written about this](https://jvns.ca/blog/2021/09/20/teaching-by-filling-in-knowledge-gaps/). People learn things in a funny order. You can get quite far into a career as a programmer with a hole in your knowledge so basic that it's a little embarrassing to describe it to another programmer.

I know because [I spent three years trying to understand Hello World](https://your-moon.github.io/s1-1-interpreter/).

There's a particular pleasure in finding out that somebody else has the exact same hole, down to its peculiar shape. And she's excited about it. *Come look at these two bytes!*

## Bob

Early in [*Crafting Interpreters*](https://craftinginterpreters.com/introduction.html), Bob wonders why books about compilers always feel obliged to explain why anybody should learn about compilers. He doubts that books on ornithology have this problem.

> They assume the reader loves birds and start teaching.

I wish I'd written that sentence.

A little further down he tells you that as a kid he used to invent keywords for programming languages in his school notebook. It took him decades to work up the courage to actually try building one. He'd got the impression that the people who could do it were a different species of programmer.

I bought his book because I wanted to build a language and needed somebody to tell me where to start.

Now, there's a fairly cheap way of reassuring somebody who's intimidated by a subject. You tell them it's easy. This works beautifully right up until they get stuck.

Bob will spend [part of a chapter](https://craftinginterpreters.com/a-virtual-machine.html) figuring out where to keep the number on the left side of a plus sign while the computer is busy working out the number on the right. At one point, in the middle of explaining subtraction, he wanders off into a little discussion of the words *minuend* and *subtrahend*. He had to look them up. He thinks the first one sounds like an Elizabethan dance.

I paid good money for a book about interpreters and I'm very glad some of it went towards that sentence.

By the time I was writing [my own language](https://your-moon.github.io/s1-1-interpreter/#designing-a-language-of-my-own-cecile), I had quite strong opinions about which of Bob's decisions I wanted to keep. I wanted different syntax. I wanted types. I wanted to write the thing in Rust.

It's a funny distance to travel in one book, from wondering whether you're the sort of person who could design a programming language to thinking, well, I wouldn't have done it *that* way.

---

The nice thing about being the reader these three seem to have in mind is that I get to be quite clever and quite ignorant at the same time. Which, on a good day, is a pretty accurate description of me.

There's a question I get about [the language I wrote with Mongolian keywords](https://your-moon.github.io/s2-1-compiler/). Why Mongolian?

I have a few answers to that question. I can talk about what I learned building the compiler, or what it's like to read a program in Mongolian. All true.

But look at this.

```
буц 0;
```

That's `return 0;`.

It makes me happy that I can write that.

I think Dan would understand wanting to know exactly how long it took the `б` to appear. I think Julia would understand wanting to know which bytes went over the wire.

And I think Bob would let me get on with telling you about the birds.
