# Understanding GO net deeply

- why there are ports?like TCP(), HTTP(80), SSH(22), FTP(21), HTTPS(443), WHOIS(43)

- “:61000”, then the listener listens on all available network interfaces
 so name one other than localhost>>

ok. :smile:  This is quite handy, as a computer usually has at least two active interfaces, the loopback interface and at least one real network card.
(it's like someone is punching my face...)

-A listener’s Accept() method waits until a connection request comes in. Then it accepts the request and returns the new connection to the caller.