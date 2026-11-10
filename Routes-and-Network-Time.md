# Routes and network time

## Routes

A *route* to a peer is a way its frames can take: the direct link, or one of the relay nodes. A relay node is a route to a peer when the server is
connected to it and has heard the peer through it (an announcement, an introduction or a frame) in the last 90 seconds. The direct link is a route
while its `r` data channel is open.

Since every frame is authenticated and numbered by the [link](Links), a server MAY send any frame by any route and change routes at any time; the
receiver accepts a frame whatever route brought it. The choice of routes is each server's own. What follows is the policy of the reference
implementation, which other servers do not depend on but which explains the traffic they see.

* **Probes.** On a linked peer, a ping is sent every second on the route in use during the first 30 seconds of the link and every 2 seconds after,
  and every 10 seconds on each other route. A ping not answered within 4 seconds counts as lost. The last 20 results of each route give its median
  round trip and its loss.
* **The route in use.** A new link starts on the direct link if it is open, else on the node that last carried news of the peer. A route that has
  answered nothing for 5 seconds is left at once for the best other one. Otherwise a route replaces the one in use when it was clearly better at 3
  evaluations in a row (one every 2 seconds) and the last change is 30 seconds old. *Clearly better*: a median round trip at least 30 ms and a
  quarter lower with no more loss; or 5 points less loss with a round trip at most a quarter higher; or, for the direct link, a round trip at most
  10 ms higher with no more loss.
* **Losing a route.** When a node is lost, or the peer's will arrives from it, the links it carried move to another route at once. When the direct
  link closes, the link moves to a node.
* **Acknowledgements and resends** go by the route in use at the moment they are sent; pongs go back by the route of their ping.

## Network time

All servers share a clock, the *network time*: the UTC time of the machine (milliseconds since 1970) plus an offset that each server adjusts
toward the others. Every time stamp of the protocol is network time: the times of envelopes and hellos (checked against a window of 120 seconds),
claims of creatures, deadlines of transfers, the ends of auras and casts, the clock that moves creatures ([Creatures](Creatures#movement-by-the-clock)),
and the act times that order reactions ([Acts](Acts)).

Every 2 seconds, a server that has at least one linked peer with a measured offset adjusts its own offset:

```
values  = { 0 } ∪ { the offset to each linked peer with a measurement }
median  = the median of values (the mean of the two middle values when their number is even)
offset  = offset + median, the step held between -100 ms and +100 ms
```

The offset to a peer is the one of the sample with the lowest round trip among the last 8 pongs from that peer (see
[Node messages](Node-Messages#ping-and-pong)). After each adjustment the samples are discarded, since they were measured against the old offset.

A server SHOULD follow this rule: a server whose clock runs apart from the others refuses their envelopes and hellos (beyond 120 seconds), and
disagrees with them about every timed state (movement by the clock, the ends of auras, deadlines).
