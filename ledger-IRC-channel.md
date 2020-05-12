`#ledger` on irc.freenode.net is the official chat channel for Ledger, hledger, and possibly other [ledger clones](Ports).

You can access it with an IRC client, or through the web via qwebirc: [#ledger](http://hledger.org/irc) (No longer available).


In 2014/5, #ledger is experiencing repeated spam incidents (along with many other channels). Tips:

### Users

Don't engage with spambots or stimulate spammers.

Ignore a spammer's (current) nick: `/ignore SPAMNICK`

Get a spammer's (current) ip address: `/whois SPAMNICK`

Ignore everyone from a specific ip address: `/ignore *!*@*IPADDR`

List #ledger operators who might be able to help:
`/msg ChanServ access #ledger list`

List Freenode staff who [might be able to help](http://freenode.net/faq.shtml#helpfromstaff):
`/stats p`

Private message to an operator or staff member:
`/privmsg nick MSG...`

Join the #freenode channel to ask for help (may or may not do much good):
`/join #freenode`

### Operators

Take/drop your operator powers, if you have them:
`/msg ChanServ [de]op #ledger MYNICK`

Ban and/or auto-kick a spammer (one or more of these should work):

- `/mode #ledger +b NICK`
- `/mode #ledger +b *!*@HOST` (`/whois NICK` to see the hostname) 
- `/msg ChanServ flags #ledger NICK +b` or
- `/msg ChanServ flags #ledger *!*@*.DOMAIN +b`
- `/msg ChanServ akick #ledger add NICK | spam`

Update the channel topic:
`/msg ChanServ topic[append] #ledger MSG...`

### Docs

- [Using the network](http://freenode.net/using_the_network.shtml)
- [FAQ](http://freenode.net/faq.shtml)
- [Freenode Chanserv Commands](http://toxin.jottit.com/freenode_chanserv_commands)
