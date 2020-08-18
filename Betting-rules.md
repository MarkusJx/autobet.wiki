As of version 1.1.0 the following rules for placing bets apply:
* The program will always bet on the horse with the highest chance of winning (so 'lowest number' e.g. would bet on 2/1 and not 3/1).
* The lowest probability the bot will bet on, is 5/1, as at least a 5/1 must exist, probably a 4/1 is the lowest (never seen 5/1 only and lower).
* Therefore, the horses probabilities can be evens, 2/1, 3/1, 4/1 and 5/1. Any other probabilities are not recognized and thus ignored by the bot.
* It will bet on evens if the next highest probability is 4/1 or lower.
* It will not bet when there are two horses with the same probability of winning higher than 5/1.
* When no bet should be placed, it will place $100 on the first horse in the list, ignoring its chance of winning. This is just to reset the probabilities, it will only lose time and a small amount of money. This 'resetting' used to be easier, but it was patched with online patch 1.49/1.50, so this is what we do now.
* When applying these rules and a bet should be placed, the program will place $10.000 (the max bet) on the horse with the highest probability of winning.

With these rules, the program should make ~$200k per hour. The betting on evens can increase the winnings by up to 20%.

After making some money in the casino, you will be banned from placing any bet in the casino for 7 days. This can happen after making anywhere between 3-5 million chips with winnings bets.