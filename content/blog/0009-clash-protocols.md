---
title: "An abstraction for circuits, clash-protocols"
date: "2026-12-07"
description: "Introducing the clash-protocols package, which allows you to build and compose circuits nicely"
disable_comments: false
author: "lara"
authorbox: true
summary: "`clash-protocols` is a package that introduces the `Circuit` type and
  useful protocols to build up bigger circuits from smaller ones.
  This post shows what motivated us to build `clash-protocols` and how
  the different concepts work together to build nice designs with ease.
  "
toc: true
mathjax: true
categories:
  - "Tutorial"
tags:
  - "Design"
---

# Introducing `clash-protocols`

Here at QBayLogic we love to use Clash to build some circuits! Some might even say Clash is good for building circuits 😲

Clash gives us the option to use abstractions that are not easily achieveable in other HDLs. We have abstractions for passing around clock signals implicitly, we have abstractions for running State monads as a circuit, we have abstractions to keep track of the latency of circuits.

But we didn't really have a powerful abstraction for circuits themselves! So we made [`clash-protocols`][git-repo]! But why, and how, and what??

One step back: one area where we really felt this lack of abstraction was with on-chip protocols.

## On-Chip Protocols

In larger designs, some parts of your circuit need to communicate with other, separate parts. Think of a CPU (executing instructions on data) that needs to talk to the main memory (contains instructions and data) for example.

This communication can be done ad-hoc, as best as those can be made to fit together, but often it makes sense to use an agreed upon protocol, a set of rules and expectations for each side of the communication.

One open-source on-chip protocol is [Wishbone](https://en.wikipedia.org/wiki/Wishbone_(computer_bus)). It has many options to be flexible in different situations, but here we show one simple use case.

One component can make a request to another, for example a read or write at an address. It will present that request to the other component until it responds with either an acknowledge (maybe with some extra data attached) or an error.

Sounds simple enough! In Clash we can use the `WishboneM2S` and `WishboneS2M` types to represent those requests and responses.

Note: some of the code here will be simplified to communicate the ideas, but don't copy the code 1:1 and expect that it compiles. Check out the actual `clash-protocols` documentation for that :)

```hs
-- 4 bytes of payload
-- 32 bits for addresses
cpu :: CpuInput -> (Signal dom (WishoneM2S 4 32), CpuOutput)
cpu input = (request, output)
  where
    (addrToRead, output) = ...
    request = wishboneM2S
		{ addr = addrToRead
		, writeEnable = False -- only read data
		-- those two fields say "request ready"
		, strobe = True
		, cycle = True
		}

memory :: Signal dom (WishboneM2S 4 32) -> Signal dom (WishboneS2M 4)
memory request = response
  where
    process ::
      WishboneM2S 4 32 ->
      Maybe (Bitvector 32) ->
      ( WishoneS2M 32 -- response
      , (BitVector 32, Maybe (BitVector 32) -- RAM addr, write data
      )
    process request ramResponse
        -- no request, no response
      | not (request.strobe && cycle) = (wishboneS2M, (0, Nothing))
        -- we got data from the RAM
      | Just ramData <- ramResponse =
          ( wishboneS2M { readData = ramData, ack = True }
          , (0, Nothing)
          )
        -- no data from RAM yet, keep requesting the addre
      | Nothing <- ramResponse, request.writeEnable =
          -- write request
          (wishboneS2M, (request.addr, Just request.writeData)
      | Nothing <- ramResponse, not request.writeEnable =
          -- read request
          (wishboneS2M, (request.addr, Nothing))

    (response, ramRequest) = process <$> request <*> ramResponse
    ramResponse = ...
```

Ok that seems easy enough. Oh wait, the CPU should receive the response as well.

```hs
cpu :: CpuInput -> Signal dom (WishboneS2M 32) -> (Signal dom (WishoneM2S 4 32), CpuOutput)
cpu input response = (request, output)
  where
    (addrToRead, output) = processResponse <$> input <*> response
    ...
```

So there is now a kind of cycle between those two components going on.

```
 Input
   |
   v
+-----+  -- Request --->  +--------+
| CPU |                   | Memory |
+-----+  <-- Response --  +--------+
   |
   v
 Output
```

So now we need to wire up those components on our chip!

```hs
chip :: CpuInput -> CpuOutput
chip input = output
  where
    ~(memRequest, output) = cpu input memResponse
    memResponse = memory memRequest
```

So we have two components, the CPU takes some CPU input and produces some output, but it also communicates with the memory, so it has an input for the response from the memory and another output for the request.. oh and we need to be careful with combinatorial cycles. Phew!

This can be done, as you can see, but it's always a little bit nerve wracking, dealing with tuples and multiple inputs and outputs. For smaller designs like this it's not a big deal, but add in UART, JTAG debugging, timer components, custom components mapped to hardware that talks with the outside world via pins. It can become a lot to manage.

What was that talk about abstraction again?

## Why `clash-protocols`?

Let's rearrange the chart a little bit.

```
Input --->  +-----+  -- Request --->  +--------+
            | CPU |                   | Memory |
Output <--  +-----+  <-- Response --  +--------+
```

The CPU has one "protocol" that it talks to on the left side (`CpuInput` and `CpuOutput`) and to the right side it talks to another component, using Wishbone requests and commands.

So what if...?

```
                      +---------+
.. <-- Protocol A --> | Circuit | <-- Protocol B --> ..
                      +---------+
```

In Haskell this could look like this

```hs
data Circuit a b = Circuit ((Forward a, Backward b) -> (Backward a, Forward b))
```

A circuit is something that communicates via a protocol `a` to the left and protocol `b` to the right. As inputs it receives the "forward" of the `a` protocol (for example Wishbone request) from the left side as well as the response/"backwards" channel of `b` protocol from the right side. It produces an output for the backward channel of `a` (for example a Wishbone response), the left side, as well as the forward for `b` to hand off to the right side.

That's a bit much to take in, but let's see how we could rewrite the `cpu` and `memory` circuits like this:
```hs
data CpuProtocol = ...
data Wishbone dom payloadBytes addrWidth = ...

cpu :: Circuit CpuProtocol (Wishbone dom 4 32)
cpu = Circuit go
  where
    go (input, memResponse) = (output, memRequest)
      where
        (addrToRead, output) = processResponse <$> input <*> response
        memRequest = ... -- same as before

-- the memory talks Wisbone on the left side and doesn't
-- need a right side
memory :: Circuit (Wishbone dom 4 32) ()
memory = Circuit go
  where
    go (request, ()) = (response, ())
      where
        (response, ramRequest) = process <$> request <*> ramResponse
        ramResponse = ...
   
    -- same as before
    process request ramResponse = ...
```

Ok that's not so different, just a little different packaging but it's the same. So what's the big deal?

Now the circuits have a defined shape. Oh, the CPU talks Wishbone on the right, the memory talks Wishbone on the left. 🤔
Sounds like composition could work!

```hs
infix 1 |>

(|>) :: Circuit a b -> Circuit b c -> Circuit a c
```

Our `chip` function can now use those new abstractions too!

```hs
chip :: Circuit CpuProtocol ()
chip = cpu |> memory
```

Oh. That's nice.

This is the basis that `clash-protocols` is built on!

The magic is more in the "protocol" part than the `Circuit` part, which is why that abstraction is not explained in super much detail here, but if you give `clash-protocols` a try, you will see that protocols also compose nicely!

For example, what if a CPU wanted to talk to memory but also to a UART? You can combine protocols with tuples!
```hs
cpu :: Circuit CpuProtocol (Wishbone dom 4 32, UartProtocol)
```

What if you want to control the CPU via JTAG?

```hs
cpu :: Circuit (CpuProtocol, Jtag) (Wishbone dom 4 32, UartProtocol)
```

What if the CPU needs exactly 3 timers too? No problem, you can have vectors of protocols too!

```hs
cpu :: Circuit (CpuProtocol, Jtag) (Wishbone dom 4 32, UartProtocol, Vec 3 TimerProtocol)
```

_This_ is the power of `clash-protocols`. It lets you define circuits that compose nicely, using protocols that also compose nicely!

## Supported Protocols out of the box

We mentioned Wishbone as a real-world on-chip protocol, but the real-world can be complex.

Sometimes you just need something simple. 😌

The simplest (useful) protocol in `clash-protocols` is a data flow protocol called [`Df`](https://github.com/clash-lang/clash-protocols/blob/e9ea57bd475cd7001e7f765be8bd75efbea4c00d/clash-protocols/src/Protocols/Df.hs#L129-L137). A request is `Maybe data` and the response can be `Ack True` or `Ack False`. But even with `Df` you can build very useful circuits (especially when you consider that you can compose protocols)!

A FIFO buffer? On the left side you can queue data with `Df` and on the right side you can accept (ACK or not) the latest element from the buffer!
```hs
fifo ::
  forall dom a depth.
  (HiddenClockResetEnable dom, KnownNat depth, NFDataX a, 1 <= depth) =>
  SNat depth ->
  Circuit (Df dom a) (Df dom a)
```
(this is the actual signature! See [here](https://github.com/clash-lang/clash-protocols/blob/4b1635ebd1a32a3ad08a6a4a3a8108d646791de7/clash-protocols/src/Protocols/Df.hs#L848-L852))

There is also `PacketStream` which is similar to `Df` but for streaming data instead of just single values. See [here](https://github.com/clash-lang/clash-protocols/blob/4b1635ebd1a32a3ad08a6a4a3a8108d646791de7/clash-protocols/src/Protocols/PacketStream/Base.hs).

Wishbone is pretty cool, but because implementing the whole specification is a lot of work and we are not done with that yet, it is currently available under an `Experimental` module. There are more useful protocols that are still work in progress or where we haven't figured out the best APIs yet, so they are also under that `Experimental` module.

For example, the simple protocol `Df` is nice, but there is also [`ReqResp`](https://github.com/clash-lang/clash-protocols/blob/e9ea57bd475cd7001e7f765be8bd75efbea4c00d/clash-protocols/src/Protocols/Experimental/ReqResp.hs#L45-L65) which, as the name hopefully implies, has requests and responses! You can send a `Maybe request` and get a `Maybe response`! Like `Df` but you can give more than an ACK or not.

Other big real-world protocols with experimental support are AXI-4 and Avalon.

Oh and when none of those fit your use case, you can use `CSignal dom a` just like `Signal`, but it's a protocol! (it uses `()` on the backward channel)

## Circuit Notation

With all those composable protocols, wiring up components can get pretty messy again! Not quite as messy as without `clash-protocols`, but you still might need to compose and de-compose protocols to make them work.

So for one last _grande_ introduction for this post: [`circuit-notation`](https://github.com/cchalmers/circuit-notation).

This is a GHC plugin that allows us to use a notation to build up circuits more easily.

The plugin is enabled within the argument to the `circuit` (lowercase) function call.

Inside of the plugin, you can wire protocols up to circuits. Important to note is that a "protocol" inside the plugin is **both the forward and backwards channel**.

You can wire up a circuit `c` with the left protocol `l` and right protocol `r` like this: `r <- c -< l`
For example, wiring up the simple `cpu` and `memory` circuits could look like this
```hs
chip :: Circuit CpuProtocol ()
chip = circuit $ \(cpuProtocol) -> do
  memoryBus <- cpu -< cpuProtocol
  memory -< memoryBus
```

It can take a bit to get used each protocol represents both forward and backwards channels, but one of the main things the protocol does is linearity checking, so each "bus" between circuits is only connected once at each end.

Ok, what about supporting JTAG and UART?

```hs
chip :: Circuit (CpuProtocol, Jtag) UartProtocol
chip = circuit $ \(cpuProtocol, jtag) -> do
  (memoryBus, uartBus) <- cpu -< (cpuProtocol, jtag)
  memory -< memoryBus
  uartCircuit -< uartBus
```

That wasn't so hard! What about the three timers?

```hs
chip :: Circuit (CpuProtocol, Jtag) UartProtocol
chip = circuit $ \(cpuProtocol, jtag) -> do
  (memoryBus, uartBus, [timer1, timer2, timer3]) <- cpu -< (cpuProtocol, jtag)
                    -- ^^^^ a protocol vec ^^^^
  memory -< memoryBus
  timer -< timer1
  timer -< timer2
  timer -< timer3
  uartCircuit -< uartBus
```

That's a bit wordy with some repetition for all the timers. But the whole point of `clash-protocols` was that we can use abstractions to make this easier!

There is `repeatC` which duplicates a circuit N times and make it accept `Vec n p` protocols.

```hs
chip :: Circuit (CpuProtocol, Jtag) UartProtocol
chip = circuit $ \(cpuProtocol, jtag) -> do
  (memoryBus, uartBus, timerBusses) <- cpu -< (cpuProtocol, jtag)
                    -- ^^^^^^^^^^^ changed
  memory -< memoryBus
  repeatC timer -< timerBusses
  uartCircuit -< uartBus
```


## Conclusion

That was a journey! But we hope you can see why this is exciting! Lots of really cool stuff can be built on top of `clash-protocols` and for many projects at QBayLogic we have switched to using `Circuit`s with great success!

If you want to get your feet wet (... or fingers? on a keyboard??) then check out the [repository][git-repo] and the [package on Hackage][hackage].

We would love to hear from you how you like it! So please write a post [on our forum](https://clash-lang.discourse.group/) or say hi in [the Discord server](https://discord.gg/rebGq25FB4), or if posting on [BlueSky](https://bsky.app/profile/clash-lang.bsky.social) or the [Fediverse](https://fosstodon.org/@ClashHDL) is more your thing, we are there too!

Thank you for reading and until next time! 👋

[git-repo]: https://github.com/clash-lang/clash-protocols
[hackage]: https://hackage-content.haskell.org/package/clash-protocols
