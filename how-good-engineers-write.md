# How Good Engineers Write

*On reading Robert Nystrom, Julia Evans and Dan Luu.*

I wanted to write about three engineers whose writing I really like. Robert Nystrom, Julia Evans and Dan Luu.

To explain what I like about Robert's writing, I have to show you something I wrote myself.

When I was working on my diploma project, I had a few questions. I wrote them down in the [README](https://github.com/your-moon/mon_lang/blob/234f51a75bbcef37fe6a4a571e4d8ba9504a27de/README.md#L15).

> Do i have to write lexer by myself?

I asked this on January 2, 2025. On January 5, I [answered my own question](https://github.com/your-moon/mon_lang/commit/39795e6f0fd1817120cb37c8df203c5a1928ae7e).

> Yes. Because that makes me understand the part of compiler

Another question was whether I should use an existing compiler backend so that the language would work on different CPU architectures.

I had an answer for this one too.

> Maybe

Very helpful.

The project was [Mon](https://github.com/your-moon/mon_lang), a programming language with Mongolian keywords. A lexer is the part that reads something like `буц 0` and figures out that `буц` is a keyword and `0` is a number.

If you've read [my post about Cecile](https://your-moon.github.io/s1-1-interpreter/) you've probably noticed something.

Hadn't I already built a programming language by then?

Yes. I started working on Cecile in 2023.

So why was I asking this in 2025?

## Bob

Let me show you something from Robert's book, [*Crafting Interpreters*](https://craftinginterpreters.com/scanning.html). In the chapter on scanning (a scanner is another name for a lexer), he uses this regular expression to match a variable name.

```
[a-zA-Z_][a-zA-Z_0-9]*
```

And here's what I had in the [very first commit of Cecile](https://github.com/your-moon/Cecile/blob/2a1f89d92cdc4b0b18533c6476c25b334cde2975/src/lexer.rs#L16-L17).

```rust
#[regex("[a-zA-Z_][a-zA-Z0-9_]*", cecile_identifier)]
Identifier(String),
```

Almost the same thing. I used a Rust library called Logos. I told it what an identifier looked like, what a number looked like and so on, and it generated the lexer for me.

Now I was building another language, partly to understand how a compiler works. If I keep using libraries for the parts I don't understand, when am I going to understand them?

Go back to Robert's book and read the few paragraphs after that regular expression. He tells you about two tools, Lex and Flex, that can generate a scanner for you. Then he explains why we're going to write it ourselves anyway. We want to understand how it works.

More or less the answer I gave myself on January 5.

In my [previous post](https://your-moon.github.io/s1-1-interpreter/#the-book-crafting-interpreters) I said the book was easy to follow. I didn't really explain why.

I had to go through two of my own GitHub repositories to explain to you why I had that question. Robert knew exactly where in the chapter I'd ask it.

## Julia

Julia Evans wanted to know [which bytes get sent when you press a key in a terminal](https://jvns.ca/blog/2022/07/20/pseudoterminals/). In the terminal she was working on, pressing Home sent these three.

```
\x1b[H
```

`\x1b` is Escape. The other two are just `[` and `H`.

Now, can I press Escape, then `[`, then `H` myself?

She tries it. The cursor goes to the beginning of the line, exactly as if she'd pressed Home.

Then she tries the same thing in fish, the shell on her computer. She presses Escape, then `[`, and a `[` appears on the screen.

This is where it gets interesting. How is the shell supposed to know whether I pressed Escape because I wanted to press Escape, or whether I'm about to send it two more bytes?

It waits.

Apparently you have to be quite fast to type a Home key by hand. After asking a friend about it, Julia increases the timeout to one second and now it works.

If I were writing that post I'd probably have gone back and added one sentence at the beginning.

*If you're using fish, set the timeout to one second before you try this.*

Very helpful of me, of course. Now you won't see the `[` and you'll have no idea why I asked you to change the timeout.

## Dan

Dan Luu wanted to know if the computers he used as a kid were actually more responsive or if he was just remembering them that way. So he carried a high-speed camera around for a few months and [measured how long it took for a character to appear on the screen](https://danluu.com/input-lag/) after he pressed a key.

An Apple IIe from 1983 took 30 milliseconds. A MacBook Pro from 2014 took 100.

Of course those are the two numbers I'd pick if I wanted to tell you how slow modern computers have become.

But look at these three rows from the same table. All three are measurements of the same computer.

| PowerSpec G405 | Time |
| --- | ---: |
| Windows | 200&nbsp;ms |
| Linux | 170&nbsp;ms |
| Linux, 60 Hz | 90&nbsp;ms |

What happened between the last two?

I had to go all the way down to the appendix. The integrated graphics on that computer only had HDMI output, and the particular monitor he connected to it only ran at 30 Hz over HDMI. For the 60 Hz test he put in a cheap graphics card.

I started reading about computers from the 1980s and somehow ended up interested in which port this guy connected his monitor to.

That's an 80 ms difference on the same machine. The difference between those two computers manufactured 31 years apart was 70 ms.

So how much of that 70 ms difference can I attribute to the age of the computers?

This is why I like Dan's long posts. I can take two numbers out of his post and make a very convincing argument. I have a much harder time doing it if you read the rest of his post too.

---

I just realized I did the same thing at the beginning of this post.

I showed you the question I asked on January 2 and the answer I wrote on January 5.

What was I doing on January 3 and 4?

Here's [the whole `lex` function on January 2](https://github.com/your-moon/mon_lang/blob/234f51a75bbcef37fe6a4a571e4d8ba9504a27de/src/lexer/lexer.zig#L11-L16). I was writing Mon in Zig at the time.

```zig
pub fn lex(expr: []const u8) !Token {
    const stdout = std.io.getStdOut().writer();
    _ = try stdout.write(expr);
    std.debug.print(@tagName(Token.Let), .{});
    return Token.Let;
}
```

In [`main`](https://github.com/your-moon/mon_lang/blob/234f51a75bbcef37fe6a4a571e4d8ba9504a27de/src/main.zig#L7) I passed in `"hi"`. It returned `Let`.

What about `"0"`? Also `Let`. `"+"`? `Let`.

On [January 3](https://github.com/your-moon/mon_lang/commit/dcee8e1df5f7ddabd7e2da1da038d2ab42862c9f) I removed the Zig code and started again in C. By the evening of [January 4](https://github.com/your-moon/mon_lang/blob/22b6f0a06868d7ff55371c4783f31c2616a5c059/scanner.c) I could give it `1+1` and it could tell me that the first `1` was a number, `+` was an operator and the second `1` was also a number.

Nothing much. But I had written that part myself.

And on January 5 I went back to the README to tell myself that yes, I should write it myself.
