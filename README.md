# Part III practice — awk pipelines on syslog.log

Practice set for the NSSA221 final, Part III. Every question is answered with **one command line**
run from this folder, using `awk` field checks (no `grep`), plus `sort`, `uniq`, `head`, `tail`, `wc`.

Answers are in **ANSWERS.md**. Try each question first, then check.

## Get it

```
git clone https://github.com/rluczyski/part3-practice.git
cd part3-practice
ls
```

You should see `syslog.log` (39,320 lines). Check: `wc -l syslog.log`

## How the log lines split into fields

awk splits on spaces. A typical failed-login line:

```
Apr 15 00:00:01 spark sshd[7798]: Failed password for root from 218.25.208.92 port 20924 ssh2
$1  $2 $3       $4    $5          $6     $7       $8  $9   $10  $11           $12  $13   $14
```

An invalid-user line has two extra words, so everything after `$9` shifts right by 2:

```
... sshd[...]: Failed password for invalid user admin from 185.110.132.54 port 50310 ssh2
               $6     $7       $8  $9      $10  $11   $12  $13            $14  $15
```

That shift is why the "loop" questions search for the word `from` instead of trusting a fixed field number.
(One invalid-user line in this log has a 27-word "username", so a fixed `$13` breaks on it; the loop doesn't.)

Useful pieces:
- Hour of a line: `split($3, clock, ":"); hour = clock[1] + 0`
- Numeric range: `$13 >= 20000 && $13 <= 30000`
- Find a word anywhere: `for (i = 10; i < NF; i++) if ($i == "from") {print $(i+1); break}`
- Count: `| wc -l`   Rank: `| sort | uniq -c | sort -nr | head -n 5`

---

## Part A — the five answer-key questions

1. **Count entries by hour.** How many log lines have a timestamp from 01:00:00 through 03:59:59?
2. **Failed root logins by source port.** Print time, source IP and port for every failed root password where the source port is 20000–30000. How many rows? What is the first row?
3. **Source IPs from invalid-user attempts.** Print the source IP of every failed password for an invalid user. How many rows? What is the first address?
4. **Top 5 source IPs.** Across all failed passwords (root and invalid users), rank the 5 most frequent source IPs with counts.
5. **Loop plus numeric range.** Across all failed passwords, print time and port where the port is 30000–40000. Use a loop to find `from`/`port`. How many rows?

## Part B — variations (same skills, different numbers)

6. **Different hour range.** How many log lines are from 08:00:00 through 11:59:59?
7. **Different port range.** Failed root passwords from ports 50000–60000: print time, IP, port. How many rows? First row?
8. **Top usernames.** For failed passwords for invalid users, rank the top 3 usernames tried.
9. **Busiest hours.** For all failed passwords, which 3 hours (00–23) have the most attempts, and how many each?
10. **Distinct attackers.** How many *different* source IPs appear in failed password lines?
11. **Loop + range on invalid users only.** Failed passwords for invalid users with port 40000–50000: print time, IP, port. How many rows? First row?
12. **One IP, one time window.** How many failed root passwords came from `182.100.67.59` between 10:00:00 and 11:59:59?
13. **The one success.** Print time, user and IP for every *accepted* login.
14. **Top IPs for invalid users.** Rank the top 3 source IPs for failed passwords for invalid users (use the loop).
15. **Middle of the ranking.** For failed root passwords, show the IPs ranked 4th through 6th (with counts).
16. **Distinct usernames.** How many different invalid usernames were tried?

## Timed drill

Pick any 3 questions you have not looked at in a day, set a 10-minute timer, and do them cold.
On exam day you get one question like these, so speed at reading fields matters more than memorizing.
