## Task 1
Command: grep -E -c "^[0-9]" firewall.log
Result: 100000
Explanation: The caret anchor `^` ensures the pattern matches only at the very beginning of each line. Combined with the character class `[0-9]`, it counts rows starting with a digit (the dates), successfully ignoring the 4 header lines starting with `#`.

## Task 2
Command: grep -E -c " (DROP|REJECT) " firewall.log
Result: 60156
Explanation: This pattern uses a capture group `()` and the alternation operator `|` to match either `DROP` or `REJECT`. The surrounding spaces act as field delimiters, ensuring it only targets the action field and avoids false positives elsewhere.

## Task 3
Command: grep -E -c " 11\." firewall.log
Result: 33217
Explanation: A leading space isolates the start of the source IP field (`src-ip`). The backslash escapes the dot `\.` to treat it as a literal period instead of a regex wildcard, ensuring the IP strictly starts with `11.`.

## Task 4
Command: grep -E -c " [0-9]{7}$" firewall.log
Result: 2343
Explanation: This command uses the digit class `[0-9]` with the exact quantifier `{7}` to target a sequence of precisely seven digits. The dollar sign anchor `$` restricts the match to the end of the line where the `size` field is located.

## Task 5
Command: sed -E '/^#/d; s/^([0-9-]+) [0-9:]+ ([A-Z]+) ([A-Z]+) .*/\1 \2 \3/' firewall.log | head -5
Result: 
2018-05-25 FORWARD TCP
2018-02-22 FORWARD UDP
2018-03-20 REJECT UDP
2018-11-08 REJECT TCP
2018-07-24 REJECT TCP
Explanation: The expression `/^#/d` deletes the comment header lines. In the substitution pattern, three separate capture groups extract the date, action, and protocol, while `.*` clears the remaining fields so backreferences `\1 \2 \3` can rebuild the line perfectly.

## Task 6
Command: grep -E -c "ACCEPT TCP .* 80 [0-9]+$" firewall.log
Result: 93
Explanation: The pattern matches `ACCEPT TCP` sequentially as they appear in the log. It uses the `.*` wildcard to clear intermediate IP addresses, and targets destination port `80` anchored right before the final numeric packet size field at the end of the line.

## Task 7
Command: grep -E -c "^[0-9-]+ 0[0-2]:" firewall.log
Result: 13138
Explanation: The character-class range `[0-2]` preceded by a zero (`0[0-2]:`) accurately captures hours 00, 01, and 02. To ensure strict sub-field positioning, it anchors to the start of the line with `^[0-9-]+ ` to validate the date format first.

## Bonus
Command: grep -E "^[^ ]+$" firewall.log
Result: Matches only the first three lines and excludes the fourth line.
Explanation: This pattern utilizes line anchors `^` and `$` enclosing a negated character class `[^ ]` with a `+` quantifier, allowing only lines composed entirely of non-space characters.