# Is the Simplicity of C Real?

I recently watched [a video][] that looked at at a quote from Linux Torvalds
    about how C maps so easily into assembly, even in squishy human brain-flesh.
It's not the best presentation, but it's good enough, and it's short, and I hate to not credit an author.
I especially liked a diagram, or rather the discussion around it, that he drew.
Essentially he makes the point explicit that while
    we often read source code and need to know how that maps to computation (in the abstract),
    we at least sometimes need to recognize that that computation runs on a computer.
The compiler does the mapping, and that's best represented back to humans as assembly,
    which overall means that prediction rough assembly code from source code is a useful skill.

Of course the bulk of the video is devoted to looking at how well C and C++ do at allowing the human to make that mental mapping to assembly.
Well, along come some comments by C++ enjoyers expressing their dissent, and that got me inspired to hop into godbolt myself.
My session is at this [short link](https://godbolt.org/z/c4jYes8sK), or if that doesn't work, an 8.5KB [long link][].

As a control, I just compiled the C code with a C++ compiler, and as expected, the assembly is identical.
That's good news for C++, because if all else fails, you can always fall back parts of your program to C.

Really though, I'm after the question of "what does ordinary C++ translate to?"
To do this, I just asked LLMs.
Normally I'm not a fan, but LLMs are genuinely great at regurgitating human cliches.
So, I asked Google "C++ print a list of numbers", and sure enough Gemini delivered what I expected.
Now, I expected the assembly to be different, probably two calls to effectively system write functions, since there are two `<<` operators,
    but if so, that would be very similar to just inlining `printf` and doing some (sophisticated) constant propagation.
Unfortunately, that was _not_ what I got, which is good news for the hypothesis, and bad news for C++; let's see:
- there are five `call` instructions, only three of which are obvious to me.
    (The third is the flush call I forgot that printf would also invoke.)
- what is `std::ctype<char>::_M_widen_init() const`?^
- `call rax`? What godforsaken reason is there for indirect call??
- I'm a little shocked to see the basic blocks laid out with so little respect for icache locality.
    I don't know if this is gcc acting up, but it's hard to imagine such a mature compiler would do that without C++ making the compiler's life hard.
- wait, where does `je .L12` transfer control?, seriously, there's only one result when I search for `.L12`.
    Maybe I just don't know asm as well as I thought, but the asm for C was so simple that a beginner could have read it.

However, I've yet to see someone give example C++ code and not get told it's not idiomatic or "modern"[^modern].
I think maybe I see what the anti-"clean code" people are basing their perception on.
So, I played around with Gemini to see what else was possible, but unfortunately again for C++, it only went downhill.

People hate iostream, but C++23 has `print` now, how exciting!
Anyway, just adding the `-std=c++23` flag took 10x longer to compile on gcc.
Just to make sure GNU weren't the issue, I tried Clang also, and while it was better, it was still something like a 6-7x slowdown.
That's embarrassing three years after the standard's publication, but I suspect it's more an issue with the standards body complicating things rather than implementors forgetting how to program.
In any case, be aware that the new standard could have major performance implications for your build times.

The most interesting bit of C++23 garbage however, was 6612 lines of assembly output, mostly just big lists of constants, including some address constants.
I bet you could fit an entire Forth implementation in that space!
At least the print function itself is comparable to `printf`, but the sheer waste of resources is too big to get not much better performance.
For comparison, compiling C took about a third of a second, while this one took over _ten full seconds_.

The next one was entirely LLM-suggested: using `ostream_iterator`.
The assembly actually looks quite good in this one: two calls per element and exactly the branches and memory loads I'd expect.
The calls are also very predictable: one for the integer, one for the newline.
That said, there's something farcical about a 172-character name like `"std::basic_ostream<char, std::char_traits<char>>& std::__ostream_insert<char, std::char_traits<char>>(std::basic_ostream<char, std::char_traits<char>>&, char const*, long)"`.
Weirdly, Godbolt doesn't even give me a horizontal scroll in the asm output panel.

So far, I've only asked the LLM for "modern" approaches, but there was someone in the comments section who very confidently asserted that
    "nobody would write C++" the "old" way like both Magicalbat and the LLM.
Leaving aside how specific a fishbowl this commenter must live in, I went ahead and wrote the same algorithm with `std::span` and then templated iterators.
These produced basically the same assembly as the original "old" C++ code.
That _would_ be a win for zero-cost abstraction, _if_ the unabstracted old school way didn't already produce pretty bad code.

Of particular note, the templated iterator actually produced zero assembly.
It's obvious of course, since template code is only generated after instantiation, but let's think about what that means for reading the assembly.
In order to verify your intuition about the assembly (what little you apparently can have in C++), you can't just write your function alone in a file and go.
Practically, you're going to find where it's instantiated and then search for that in the assembly for the whole translation unit.
Worse, your verification is only as powerful as the single instantiation you look at;
    other instantiations may or may not perform worse just because the compiler couldn't unroll well enough with a different type argument.

With all that yapping done, I'd say with the rigor of Mythbusters that Linus' belief is confirmed.
The goal of marrying powerful abstractions with high performance is certainly an admiral goal,
    but it seems C++ has missed the mark and found itself in an awkward worst-of-both-worlds position.
If I care deeply about performance to the point where I need a systems programming language, C is much better suited to that task.
If I need to build an application with merely decent performance, I'd go with literally any other compiled language with a garbage collector.
Often the development cost of manual memory management is too big to justify the at-best modest performance gains of abandoning a managed heap.


[a video]: https://www.youtube.com/watch?v=2BjPuu-OvpQ
[long link]: https://godbolt.org/#z:OYLghAFBqd5QCxAYwPYBMCmBRdBLAF1QCcAaPECAMzwBtMA7AQwFtMQByARg9KtQYEAysib0QXACx8BBAKoBnTAAUAHpwAMvAFYTStJg1AB9U8lIAHQ5gByrdqeMBhUkvrICeAZUbonqWgBXFgYQACZSXwAZPAZbYIAjTGIQAA5LVAVCLwZ/IJDwjKzPARi4m0TktNdMdxKGIQImYgI84NCuGrqcxuaCMviWJJTOhSaWtoLR8f7YweGJAEpXVEDiZHYOAFIwgGZY5CCsAGot3acx/EEAOgQz7C2NAEEd/YZDwJOzi4J8VFv7o8Xs8AG6oPDoY4WYixAjGBiVYgKCBZABemGMBGODFIx1h2OCCi2AFYAEIMEkAEUWpwA7KSgccmcd%2BMRjii8OjMXjTrtKccNGdSTzvtihXidgywqSaVt6YzmYrobCqBAdmEdsT0CSnBSwhECSwiWS8FTFkKFUy5ZSgdaOMtaJxibxQhwtKRUCBHC4CJp7aQIEg0FhcIQSORKDR6Mw2JweDJBCIxOwpAn5Eo1H7SLoIgYjChJZLLNY7LGOE5C9LjglAljCGAOApjtpAmNjk5eG5MB4cj4GH4Au0QJIItE5hUhlVpBZMtkBJMOkU5wwBhOFtIuz2BL0JoOCiOut36jvZuVEcPXDMF3oxn1V%2BfJMsFKt1ptXgcjpheU5kJdYYDnnfd5P2/X9fi8ADgSeMEIShGFBHhRFkTRDEsRxPFBAAKkNBRZXlZ5FVZdkUO5PBeX5QVdmFMjRQpKiJWlSU8IZAjFWZZVBFVdVNW1YldXVXEESNElSVNYlqQtVirVpG1AJk/1HQ4Z1SFdd1PXLSthRrOsCAbJsWzbDtSF9N1/UDFAMBwfAiDIChqDoRh7DjXh%2BETURxFTVz0xUdRTOzEBdn0QxQGQTTi3KJyOAAFVQCx2zzABrZJO1qI9ewgXxr12ABOSJ%2B3vScRmnWd6iyjQl3qAqFi4QLN2PK891CHLDy3BoZiqqpU1vXd8ia8rutPeZOt2J8Xw2TgAHoJuOKKEDwJt5uOTBVCYDxaAAT2OBBUAAd2OABJY4dqYJsmkCYAEDrBhjgUZBtoCa4gSmma5oW06EC/GgkSxYMvwSWhUGQBLjgIBAmCxABxTAWFiMjgCYEEvzYY4mCoAhkhRm7MGaO6WRIU59QrRiqw4rEmGOWh5qxVAqENYYiX1UgnumymLoIDaUfQJgLHRyEiGOFgmCSvEyZupp%2BzEARPsCd56mOYhwY%2BtlQcMU4ADYNEF2IIHNDXHueZ6IAAeQQXFDEhQ6FB2wg7swSEGx1BgGxB1B1Y0S4QBAXxaC2DWbtduIdspuImx21ZaEhMPiGBgRjgAdVidBdoUa5zQNibmYOrEkliYAQY%2Blk8G%2B%2BXMAUQJaCxMvgGAUuCCbZ82FB3OUYSVYsW2va0BYFhY6bptuehVBVoQPF%2B%2BQYhMibX6EhO0v9aeZ6ouIQIvyJqVhVWgJ1vR0O6FoY4aeONA1iUG7zprttCFHp2OCxdUe6wYg9QNHawfRxHlbfgXsYYfusU8ZGh8dowk8EYeeto9gfk%2BF%2Bb4XgxjEGxiwSCQEPhfHOIjDwJBkGgnBJCUmiFCrIV%2BJ7DBNlYGCHuHTZIuE6QsSeIRfGEB8RCWOCAKhSJmKWjYh7CytZvy0WCPw84Yt0Ce29pJehzJrS2nkg6J0LoszqRinFJwiVkrGT9Mscyv1Qw2QjPZaMkV4xeSTB5aQXlFA%2BSzLoaQeYQphSsBFMsqjDBJTZGvSUexjgpW6N4DK/ZrySFpHldAHURi5RnMUHI15OiROXGEiQuU6o9Aar1YcwTknbnauOc8XAkmpKHNMO8OTCqJNGmscaHBnpx1qLQXEh1RDEBhHbA%2B11QZfjQAwD%2BChwY5BRmjDGyj4quOSEzdOKN%2BwowUElSECgLDdjwDQdyHMiLkw8dKLx3Scjz2evtBssymCbXaQgvS2JXZJDiDQK6%2BcvzPgqR0yyGF86LVEEoMZC9praQPiPFgm0o7oFxAZLEANUDA3BvncFJ0lBDA5m3CwtYwBgFtOMuQcRVDzI8HbDauI%2B5H0eUQUFxxjAsECHdYwFMBA12Vq7LuFgHIQraQXdUARtT6hRhYQew8dnTSGS4hgbiXaEq4BoMImsFC4lfskbG71FpS0FcDYVtJspcCNNy44Tx%2B54pYFYGEz50IWAMLEds8rjhhGytlVVmc9kcBYGcrEy1Vrs02mXBBR1to3W2uXSESQlpDGaArBQSgAWZy%2BYsg6W0mB81dsAFegacUF1vBLYg6Ap6oG7oQdGX4w5eojYjF2IMhZI0yNTWm7TqwGDYOA8ZGqJlTIhJgXESRWRfjLb9PGbJ8FCXpjreNUrTlMFbnwrgxINAaApnMJsh8DBJFoCnTOAAJKWYxsXhrBnmhgrt63k1fuC3Fi1VmTMOknG%2BP1mgNpDXw%2BsjYlobvOiPfmPryat1QHXAgCsOUtMTkXI8ABaUGCDI0tIAGIkFBnibV9A2CCF6QIKtLxIHAWgd%2BUmyCEOoJgego8WDdgPEAjg2CnakIomISAUh2GnD/hw%2Bwmhco6EMLZEwwQhpWHUc4VJbhJHSa0AYGqfUtHpGM0NOaKiXDpFyUpApeRKlFGcD5QK9ZpIvG8BMloLRQZLK6PDHZKMjkyzGNkKYlM5jZCWMzH5XQxIgr5lCsTUk4VbCRTkxjI2jQAMsB8WlPxmVGp6DHGeUpESSrRJ87EoLpQSkLCSalVqJ4YktXqsU/zkXLx9DiwNBJ2VymvkmtNKGMMGBkTEM%2BM%2B1da4tNxVLH9wdkhqohngRGjKvzRmAGBw%2BCnsT2HFQdBstqN0/QECCA45XXqjwmZtaVeAMb8wA%2BgNVs0vxQuhv9Ta80T03KOiQMYja%2BHWttWMPeLITrIFiODYb4NM5ltigAzkGNRBrZrv/AuXaMaH2WRheBpL6hNiTjtNprspZweejYXa9Tjj4EhH1vAGwIWQ2hrDOCmAqDUKxv2ZuUQgNHzBgrTFSJ5aKym2Da6vt3YkfERrd5z0%2Bsw/DXd8t9gRbtrxMADd8E85loUBunaVADBJR/ZNtsLm5tfx6RCUH/AZZ8y/g08O6A1tApusdOKbd1uB2q08ircQjqEE9aLQWgb6stvWvMpaTSSBquUMkMGFh3owI1pcYwxa3PGEIMkcGWC/aE/QPQJsqu5h4q6dQvpsJkjMFoBtM4QGrW02fBKmXq6EYtppYTmu63bzowPrTY%2B/9o2YB0vmqnb7DAKAMOnlEhzGcJBO8QTacLazCcj3hj5L1FoK2OXBVAiMbdQnBIIeNqwLogEzk%2BzAwBYhxHce34ACtu4Y1Ww2frDAqAT0EC062YGlCYGbv%2B/vI8AaRsnbTdU6IJ4/rQGMdULd4GOpyOKofkzVbLXmS0Y1g8p%2BsDYGyJOpc1v4Cvx4G5RotQne38PcMIqIzc5sJcbAwwW%2BH0LAuIm%2BxycGKCIE3wYgwAJA2uSCOGECbw6G34cCb6iCqGeBqB5wLure2GuG8GpBSG3wZGxA2C0EuCcEsIBC3aPCDB5CBAlCz2HCtCXCPCaAFg60EAfBKcSQo%2BPGyw1G1wvgPaIinsjuiCzu6MlBjB5BFCOGxGoivCBAuI3EfEz8iwwmdCdociSkCifk6kTmbILmRBrAymmiAY6mIY1kWmkYDkMYmw%2BmbkyYEgxmggpmvk7ougasVm9itm9mpYmw7WPCcyhgHmrUfYA4aS2U0gfmQ0KQ4RcSpUPm6RFUOQCS4RmSbUqWPmastU0WCWLQxRKWPUQ4lR9Rg0a4VQasWWlSuyxwD21OZaxO8RjixO38Re1OyyyOZ6a2YwpKwMa%2BI8DBt%2B4yoaDAwczcREIK1uo2AGYe42J060uI60DYCUnOaqQgqAgkL6AspKPyJAieN05eSQ60AgkcX8x0/ctAM2zqTAsERq6oth7Ymkew6ogOPKBcAgHMAGeq4aUCJwV8i0SQogrYX4h8DcX4SU60rczQkc/qXgbIi2LQsB524y6oG6rSWaqwR0ICLaBcVAMsrU46wsfcIkTQCUEBxwXB4k1wL0mAfyce1wfJBaws5MAxhgQJyKTepIRyBcx0exxweW8OiJkIxOXGFI5O7eM8y21Y3YTAiJ/xtmXirx6uBcnS6MqgWI1s/Yu0aq/g2qdABJ2ehKtIaswqRorSmMGBGAYOhyuIxWlsa%2Bts3qq0wM/MhBbmZskyZaACX46AE8H6UaxwqQYQkglq4y%2B0WI8uSOFc9JRarqh8QpmatAgs6EXyZaXMTQo2KJTcRg%2BeL6mAaq%2B0tMjxgQDYrqIKLJVZrIx0ya%2BaPcg2VZ/MCmewuItKDkkZU8qsPRIKqAU5RgCBDWrpM8WQyAeKWAaq2Ac56ZmAdssBsqEct2%2BKCAE8d6mMA5uwWqdK9A1KhKiZGgFqXWr8UOI8i0S2zQUKzcjAO%2ByBaGZBFGyhrAJB0JGGFwgxOBjeMEeC8EcI4hOhnsCRdEP4Agl8Wh2ArGAh7GREjGaEgibC4hbGkibEihehQiTgzG3wooPC4iIm7GYmLwsi%2BgUmqkvANhmkBFsFThpkamFkbhYYtknhhiemLkBm7kRmaYwR1iIAwSdiBYURjiDmzizFUU0MBqp2FsahbuSISR9QKR14aslmmRrR2RhR84FRlmuRRREWbR8WKS5RaSOlllWSiWWRIAJRBSBQtl6W5l2RHRmwi8I2cqLe2M2xLIMsDAMp8J2pp8DShg8%2BzYrYwKU5YKj2C2gaS2G0Qu4KPSyMaJGJXZnZMI%2BMS%2BaaBMYQcRJGsFF%2BRW0aCe62V2OQmc6o82PJOaiBSsApC2xwfJnJ%2BM6MEGylmpUhEykIvgIsruNkDMYQwJxwRs7wX4h0GBiVZ5Dk1KHqu03862v0uIV88ugQ1uueTYlamcAAmqsM2S2rUs3MjCrHfBrD%2BkbLsEMfQAnk2MYDQIjOSm9rEB9q1ESLsA3lBCgXQeQapWQiBTQQBd%2BJTOfiDf9Wgj%2BfAsQVDV%2BQDU4FwVDc8N1Upent8DwrEPCnCBQWpVnKMixYwKArUM9eRqmckJQkICTZBGBawQhNVsiJTWyJIbELiDTUxr4LhfRuyNqcGXfHyH1bEOKFfIimcPyL4OKJpIQDzfhQRVnkRccJhFfKRcIuRf2D7JRXhXSLJDRXrUCAQEbnbIjiDMbTTNBaRlhhoRRkhfxjJNcGzdITSPLUyHgMYBvsYK/OtMYPzagMYMtFTN9XQs9EbfMlgNHqVSTXMLQOTTbe7Z7d7b7bWP7YHWMN9chSiVLJiLUsShiEne7XdnCIiZiK9BImHSbZHboSjbbTwThp7PjTZK7c3d8qXfNM7goMYB3BIvTcOfQB7WmrnnNEYMYNCLnkbaPQ9UoMYIEDtIEEwh7ZuV7QgD7X7QHaoEHcLehKgAgG3Z3e3R3DeugHLUyPgkzRAE7Qgf2KYTIgbdWpMmGo2SdRtv2MkM3N7d1jameYagVjOSLKcmFTqb8scK2IEGIEVTNutk8MoEeoDGNRfujHdAVgAI4ryHYOSzZWpHQk35oiROAcoABKiOUq01VIgYBABA1uIAU0jA1wyAHKCCSOCC01dDaaE09DFg7DsgXx4%2BE0DBE0TtMhJ0xwjZYOZxF681WQzO4MawM1eMEuR0wjBwaaBque7Absjd%2BMTtOsFoesmcs04KX%2BT1fW5KrZWZmMWxJcBAawbSxtYZkIr2L4p8sJHO8%2BJxrsxySMsVmp/sjcw9wAP6FZ/jHWbACRGwXWMIbMEemcpIWpOph0lMDJrslMtxvybgtMkBPSfyTWBuTy5M8uUcEcFO00h0b6k2ipduJGDBDdQN7u5U1YfCG6%2Bx5JWxHMa6txWT626NJetZ%2BjRpJACCcyTxzcScyAwQJNMG10Rq86J0SUYeG2OaPqxOTtrCbCLNA69AIM5ElCWIP6lC6zTdPBej4yAA0pznaZ/basss3FfLHOTMTgAGrW0HQUKqmHTZoRwUku7NOBDdGxpBoiwGEawHOMJPOYJsj7SCC6waBqpPDhnnKfRfFkDPJvQlxiAczy6qzzRlxZra7rajPjPQZyw1zj6TNC59rXokkQmxwf34MWBENMOMDQ7HwRxrbtN3GwT9FVPW3fBRSkBPBh6AxqX3A1MjVaMj7azQv5orOzG9p3HIzSnHAzPTK1JiOlwizXCSaWHSbWGybyWKU9MqVivqUaLsXLAJQgAjp0UcCSC8AsASCjo6tqScCdggDlQqZmQwCIAWQ2kXn6J91VDIDABcBqwRBRhqEKCUAJBZiV7MDV7OSkCxvNDrRGwJDaBHgJtdxQYEBTUbRZhYA1jABODouRvcC8BYCFnADiB%2BT4AII9id5ZjLTdi1g%2BG8DB6KTuiUwJAKzV7%2BBYBZhlP2tlukAfytxKCUjQzBTBygDsV8AGDAAKAPOTY7RGzzKui%2BHCBCUBEiUZghE6B6CSWODmBduRuQDLA1UIWcA3W7CMUfwwhYCns9oyUxFeimAuClFaUhYhIJKhZRJGVpK/vxIeU3jVFWUNFTB2VlG1HAdFLgeLjuVJadReVLDWvKQMUeivvOCmuqYuE%2BvnmjJ2QBspDBuht8B0ARtRsxtV7rQJtJvV6pvpseCZtprZu5s0c1uYCFvFth6lvxgVtTubDui1tpQNt%2BRNtjPowJvttZhds9vrR9uCfKYwhDvxijuZCYATuVvTvOHc5MALtLuYArtrsJsmJbueQma7tiW5jBRSXrz6B4AJCPvns8w35Xu3W3vJD3ulzwDLDPuObMWhq6TXry5GQfv%2BKpGFLfsweGW5BfumXhaIcjCQexZfulEng/vNFpbZKJcod3LZZhAWFocyYaS2YNM6SnIhdsU4faIqOLX%2Bu1cXkgAkdhvkfUKUd%2BR0fsfxidcMcZvDtZsk1sf5ucfnTcezoJv8dGDVtCffr1vedieqDNuSfDvSd%2BSyfJsKcDvKcJtqfjuTtTe5w6fzuLvLuruMAmeCX%2BHmdBGWfmYBQRG2dFgns%2BcegueXscDXsedNL1pOfRGRS8pqLEAaXpTeYAdRc5eAd5Fg/xcrjRdpcuXwegf2XQcQ%2BZepfZeOVcDIcjSodWHOvRSxTDL8rqIescVEf1e%2BtVDNdkcVxtcX1Udxtde8A9dpt9fxgDeCBDccdcclsTf7dVuKekDCdzelvujicttScr4du8Dre9uWRbd4Aqe8C7caf8/aezu6f6enfGfDumdXeBHeRmahEXiSU2Z2fPdnuvdfZXuXAS3M6BAAmnmfceh3s/cvd%2BfOKA%2B6nrx7DA9eYBJft6W5IxdxYw8Zfw/WWRcR8o%2BY9o9g8IeY/IePi49OuMWyZe8nlVdmTqaU88UQBEdNchste09Ijtfuide0fUe9dMf9cseDfLHsdCcjdFu8/DuTcC/5uzeeCidi%2BLcSetvkBS8ycOdyebd%2BSDs7fJBjuq9aeHca/HcGdGfne6%2BXdmI7tWJ3eWam9hQW89oXu/xuc3su%2Bedu%2BW8e%2BxFe/2FuZ%2B%2BhDhdxZB%2BlKQ/BbQ9haw%2Bo/R%2BtCpdI9QctHB8DRZcOV9KuXMaOwGJCFc8eafcsJf1cyIIs%2BZPBrgR0oAF9qe4bOntGw67UdK%2BjPaviZHZ519OeDfYbjzx4588tOgvYXt33m698luA/Vbp2xH4bd5e4/bbsOxV6acp2c/HDprxO6Gczu67ASn4TX4WJbuxvcItvyiK79nO1vD7u52P7fcH27vEsP51K7CkGAN/T9mDwf7VQQ%2BcXV/uH2/4pd4%2BBgjHkANg6f94%2BJg3JMh3aIp90OTFFQaVUcRwDcO5PQjggOI5F8aeFHenhgMZ5YDk2OA5jjPgIF5tueo3VvnxzV7kCu%2BBuUXrwHF7Ld4wdAmXgwLl79tmBivSfsQGn7sCDu%2BYefnpx4FL9%2BBaYQzNu2EEb9jeElGzmbye4Odfu%2B/Uts7w7wn8FBZ/JQXJVK4KUeqvMQmuoQUDqC7%2BgffKNFxh6h89BcPYwZHwg4f9w%2BCPG8JYMf7IdaQ4A1PhhxK7rwZoBrXqiCxNak9zWlrcqIpFtZrD1Irrd1pogsJhAIB6wuAcsC2TeBJAQAA%3D

[^1]: What even does "modern C++" mean? Back in 2011, everyone was talking about modern C++, and now in 2026, they're all talking about a completely different modern C++ and getting all contemptuous of modern C++, uh, I mean, the 2011 modern C++.
