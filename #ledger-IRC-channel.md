`#ledger` on irc.freenode.net is the official chat channel for Ledger, hledger, and possibly other ledger clones.

You can access it with an IRC client, or through the web via qwebirc: [#ledger](http://hledger.org/irc).

In 2014/5, there have been repeated spam incidents.
Gather any useful tips for users and channel operators here.

Docs:

- [Using the network](http://freenode.net/using_the_network.shtml)
- [FAQ](http://freenode.net/faq.shtml)
- [Freenode Chanserv Commands](http://toxin.jottit.com/freenode_chanserv_commands)

Users:

List Freenode staff currently available to help (cf http://freenode.net/faq.shtml#helpfromstaff):
`/stat p`

Operators:

Take/drop your operator powers, if you have them:
`/msg ChanServ [de]op #ledger MYNICK`

Auto-kick SPAMNICK whenever it enters the channel:
`/msg ChanServ akick #ledger add SPAMNICK | spam`

Another way to auto-kickban:
```
/msg ChanServ FLAGS #ledger SPAMNICK +b
/msg ChanServ FLAGS #ledger SPAMUSER!*@*.SPAMDOMAIN.TLD +b
```
