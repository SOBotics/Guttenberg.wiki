Welcome to the Guttenberg wiki!

# What is Guttenberg?

Guttenberg is a bot that searches for plagiarism on Stack Overflow


# How does it work?

Every 60 seconds, Guttenberg fetches the most recent answers (the "targets") on Stack Overflow. For each of these answers, possibly related posts (for example answers to related questions) are collected. Each related post will be compared with the "target" and the [Jaro-Winkler distance](https://en.wikipedia.org/wiki/Jaro–Winkler_distance) will be calculated. If one of the comparison reaches a certain score, a message like this will be posted in chat:

![](https://i.imgur.com/HhwCWJr.png)