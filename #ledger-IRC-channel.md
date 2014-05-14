`#ledger` on irc.freenode.net is the official chat channel for Ledger, hledger, and possibly other [ledger clones](Ports).

You can access it with an IRC client, or through the web via qwebirc: [#ledger](http://hledger.org/irc).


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

Auto-kick SPAMNICK whenever it enters:
`/msg ChanServ akick #ledger add SPAMNICK | spam`

Another way to auto-kickban:
`/msg ChanServ flags #ledger SPAMNICK +b` or
`/msg ChanServ flags #ledger SPAMUSER!*@*.SPAMDOMAIN.TLD +b`

Or perhaps this works better:
`/mode +b SPAMNICK` or `/mode +b SPAMUSER!*@*.SPAMDOMAIN.TLD`

Update the channel topic:
`/msg ChanServ topic[append] #ledger MSG...`

### Docs

- [Using the network](http://freenode.net/using_the_network.shtml)
- [FAQ](http://freenode.net/faq.shtml)
- [Freenode Chanserv Commands](http://toxin.jottit.com/freenode_chanserv_commands)
