## UDP
Recently iOS games using DR have had issues getting accepted on the Apple App Store due to an inability to connect to the server. There's [some speculation](https://developer.apple.com/forums/thread/133938) that this is caused by Apple's teams working from home and over a VPN that does not support UDP or a recent change to their firewall. The issue only appears during the approval process and has not yet been acknowledged by Apple.

From DR users's personal finding (please tag yourself for credit here David!), outgoing UDP traffic seems fine but inbound UDP traffic may be blocked.

The issue affects DarkRift's default Bichannel Listener as it makes use of UDP for unreliable packets but will affect any UDP based network listeners. Therefore the easiest solution is to switch to a network listener that is solely TCP based such as [this](https://github.com/flejmer/DarkRift2-WebSocketListener) websockets listener.

If UDP traffic is necessary for your game, it is possible to get accepted by primarily using a UDP based listener (UDP is fine on iOS devices, it's just during approval it does not work) and switch to a TCP based listener if the UDP listener cannot connect. A DR server can be configured with multiple network listeners transparently to plugins, so no server-side code changes need to be made, but the fallback logic will need to be added client side.

There are plans to add a built in TCP only listener to DarkRift in the near future and this article will be updated if that happens.

Once approved, Apple can be much more lax on accepting apps so it may be possible to get updates approved even if they cannot connect during testing.

## Operation on non-blocking socket would block
An additional issue currently seen on iOS devices is a `System.Net.Sockets.SocketException (0x80004005): Operation on non-blocking socket would block`.

This seems to be thrown when DR's Bichannel Listener tries to receive a UDP packet from the server but must wait to receive it as it has not yet arrived. This is a bug in the listener on iOS and the best way around it is to switch to a different listener currently. This occurrs outside of the App Store approval process but is much more common there.