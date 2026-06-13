task 1 
Write one command that counts the number of firewall 
@Dicami ➜ /workspaces/regex-firewall (main) $ grep -E -c "^[0-9]" firewall.log
100000 
The caret anchor (^) ensures that the pattern matches only at the very beginning of each line. By combining it with the character class [0-9], the command counts lines that start with a numeric digit the dates in the log, successfully ignoring the 4 header lines