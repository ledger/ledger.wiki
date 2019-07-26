
Currency trading accounts allows one to keep track of currency gains and
losses at any instant of time.\
This means that for any given period, the balance sheet will change by
the profit earned during that period.\
For a fuller description of currency trading accounts and their
motivation see
[here](http://www.mathstat.dal.ca/~selinger/accounting/tutorial.html#4).
Do note that though we talk about "currency" trading accounts here, this
same technique works for all commodities, not just currencies.

We'll start by banking 10,000 Australian dollars.

    <code>
    2009/01/01 First sale
            Income:Sales                            -10000.00 AUD
            Assets:Bank                              10000.00 AUD
    </code>

\
Now on the first of February we'll receive a bill 1,000 euros for
Marketing.\
The key point is that we route all of our currency trades through the
currency trading accounts, and record them as tuples like "AUD:EUR" and
"EUR:AUD" to denote which currency they are being converted from and to.

    <code>
    P 2009/02/01 EUR 2.00 AUD
    2009/02/01 Marketing (1 EUR = 2.00 AUD)
            Expenses:Marketing                            2000.00 AUD
            Equity:Trading:Currency:AUD:EUR              -2000.00 AUD
            Equity:Trading:Currency:EUR:AUD               1000.00 EUR
            Liabilities:Accounts Payable:EUR             -1000.00 EUR
    </code>

\
Now on the 15th of February the Euro will only be worth \$1.90.

    <code>
    P 2009/02/15 EUR 1.90 AUD
    </code>

\
Now let's look at our balance sheet with the euro liability transformed
into Australian dollars.\
Note that "-X" is only supported in ledger 3 or later.

    <code>
    $ ledger -X AUD -f invoice.dat bal assets liabilities
           10,000.00 AUD  Assets:Bank
           -1,900.00 AUD  Liabilities:Accounts Payable:EUR
    --------------------
            8,100.00 AUD
    </code>

\
and the income statement

    <code>
    $ ledger -X AUD -f invoice.dat bal income expenses currency
             -100.00 AUD  Equity:Trading:Currency
           -2,000.00 AUD    AUD:EUR
            1,900.00 AUD    EUR:AUD
            2,000.00 AUD  Expenses:Marketing
          -10,000.00 AUD  Income:Sales
    --------------------
           -8,100.00 AUD
    </code>

\
The key point to note is that our "Equity:Trading:Currency" account has
a profit of \$100 in it.\
Note that this currency gain is currently an unrealized gain.

On the first of March we'll pay this invoice, except the euro will now
be worth \$1.95.\
Again note that route all of our currency conversions through our
trading account.

    <code>
    P 2009/03/01 EUR 1.95 AUD
    2009/03/01 Pay Marketing Invoice (1 EUR = 1.95 AUD)
            Assets:Bank                              -1950.00 AUD
            Equity:Trading:Currency:AUD:EUR           1950.00 AUD
            Equity:Trading:Currency:EUR:AUD          -1000.00 EUR
            Liabilities:Accounts Payable:EUR          1000.00 EUR
    </code>

Here is the balance sheet

    <code>
    $ ledger -X AUD -f invoice.dat bal assets liabilities      
            8,050.00 AUD  Assets:Bank
    </code>

\
and the income statement

```
    $ ledger -X AUD -f invoice.dat bal income expenses currency
              -50.00 AUD  Equity:Trading:Currency:AUD:EUR
            2,000.00 AUD  Expenses:Marketing
          -10,000.00 AUD  Income:Sales
    --------------------
           -8,050.00 AUD
```

As you can see our currency gain (unrealized) has fallen from \$100 to
\$50 as the exchange rate has moved again.\
However at all times our balance sheet matched our income statement.

Note that the currency "gain" is denoted by a negative number, since it
is a kind of income, and increases in income are negative. If you want
to report the gain in the income statement as a positive number, then
use the <code>---invert</code> option:

```
    $ ledger -X AUD -f invoice.dat bal income expenses currency --invert
               50.00 AUD  Equity:Trading:Currency:AUD:EUR
           -2,000.00 AUD  Expenses:Marketing
           10,000.00 AUD  Income:Sales
    --------------------
            8,050.00 AUD
```
