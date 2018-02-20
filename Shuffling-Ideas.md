# Ideas

NOTE: in the following, a `deck` is actually a `shuffle`.

Define composition operations across decks and a mathematical-like notation for these operations. In this notation, a deck is identified by a `name`, like `dice` or `french_clubs`. Possible operations (all output a deck):

- shuffle: unary operator, generates a shuffled version of the original deck

      deck%

- sort: unary operator, sorts elements based on their identifiers lexicographic order

      deck@

- extraction of one element: much like a single element in a Perl's array, indexes are zero-based and negatives do what you think from past-the-end of the deck:

     deck[3]

- extraction of elements: take only some elements from the deck, much like the range operator in Perl. Indexes are zero-based, negative values are referred to the one-past-end element, so `-1` indicates the last element, `-2` the element before the last one, etc. so this is valid indeed:

      deck[2..-3]

- sum: create a new deck with all items from the first and all items from the second. Items can be repeated and can therefore appear any number of times

      deck1 + deck2

- subtraction: create a new deck with all elements in one deck minus elements in the other deck. The removal process is as follows:

    - the first deck is copied over in the result
    - the second deck is scanned item per item
        - each item is searched in the result in order, and when found it is removed and the search ended

    This leaves the possibility that a duplicated item in the first deck can still "survive" in the result.

    Example (note that order in `deck2` does not really mean anything, while order in `deck1` does):

      deck1         = < card1 card2 card3 card4 card5 card4 card5 card6 >
      deck2         = <       card2       card4                   card6 >
      deck1 - deck2 = < card1       card3       card5 card4 card5       >


- replication by an integer: create a new deck with `n` replicas of the original one, same as summing things `n` times consistently with the usual definition of sum. Assimilated to the `x` operator in Perl:

      deck x 3

- iteration by an integer: apply the operations `n` times. When applied to a plain deck it is the same as multiplication; when applied to a more complex operation it repeats the operation `n` times collecting the results (which might differ from call to call).

      deck * 2

- integers might be substituted by random integer-drawing expressions like this:

      {2,3,5,8..13}

    which mean "get any elements inside", with `8..13` representing all integers between `8` and `13` included

- round parentheses are used for grouping and setting/enforcing precedence:

      ((deck1 + deck2)%[0..3] + deck3%) x 2

   The above example means: take `deck1` and `deck2` and form a deck out of them. Shuffle it and take (the first) four cards, add them to the whole shuffled `deck3`. Repeat this whole procedure two times and gather all results.

Possible uses:

- deal 5 dice: define a dice having `6` cards (or whatever number of faces your die has) and write:

      dice%[0] * 5

- transform a *French* deck:

                 0  1      6  7  8  9   10 11 12 13     50 51
      french = < 1H 2H ... 7H 8H 9H 10H JH QH KH 1D ... QS KS >

   into an *Italian* one, in a few possible ways:

      french[0..6] + french[10..19] + french[23..32] + french[36..45] + french[49..51]
      french[0..6, 10..19, 23..32, 35..45, 49..51]
      french - french[7..9] - french[20..22] - french[33..35] - french[46..48]

   the latter being what you would *actually* do on a real deck of cards

- ... and deal 6 cards randomly out of it

      (french - french[7..9] - french[20..22] - french[33..35] - french[46..48])%[0..5]

- ... or deal one card only, which can be done in two ways (depending on where you put the randomness):

      (french - french[7..9] - french[20..22] - french[33..35] - french[46..48])%[0]
      (french - french[7..9] - french[20..22] - french[33..35] - french[46..48])[{0..39}]
