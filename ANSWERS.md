# Answers

All commands were run on this repo's `syslog.log` (39,320 lines) and the outputs below are what they printed.
Part A commands are the instructor's answer key, word for word.

## Part A — answer key

### 1. Count entries by hour (01–03)
```
awk '{split($3, clock, ":"); hour = clock[1] + 0; if (hour >= 1 && hour <= 3) print $0}' syslog.log | wc -l
```
**6547**

### 2. Failed root logins, port 20000–30000
```
awk '$6 == "Failed" && $7 == "password" && $8 == "for" && $9 == "root" && $13 >= 20000 && $13 <= 30000 {print $3, $11, $13}' syslog.log
```
**2120 rows.** First row: `00:00:01 218.25.208.92 20924`
(Add `| wc -l` to count, `| head -n 1` for the first row.)

### 3. Source IPs from invalid-user attempts
```
awk '$6 == "Failed" && $7 == "password" && $8 == "for" && $9 == "invalid" && $10 == "user" {for (i = 12; i < NF; i++) if ($i == "from") {print $(i+1); break}}' syslog.log
```
**242 rows.** First address: `185.110.132.54`

### 4. Top 5 source IPs
```
awk '$6 == "Failed" && $7 == "password" && $8 == "for" {for (i = 10; i < NF; i++) if ($i == "from") {print $(i+1); break}}' syslog.log | sort | uniq -c | sort -nr | head -n 5
```
```
   6749 182.100.67.59
   3379 183.3.202.111
   3085 218.25.208.92
    142 41.223.57.47
     87 195.154.49.74
```

### 5. Loop + port 30000–40000
```
awk '$6 == "Failed" && $7 == "password" && $8 == "for" {for (i = 10; i < NF; i++) if ($i == "from" && $(i+2) == "port") {port = $(i+3) + 0; if (port >= 30000 && port <= 40000) print $3, port; break}}' syslog.log
```
**2289 rows** (2246 root + 43 invalid-user).

## Part B — variations

### 6. Lines from 08:00 through 11:59
```
awk '{split($3, clock, ":"); hour = clock[1] + 0; if (hour >= 8 && hour <= 11) print $0}' syslog.log | wc -l
```
**14412**

### 7. Failed root logins, port 50000–60000
```
awk '$6 == "Failed" && $7 == "password" && $8 == "for" && $9 == "root" && $13 >= 50000 && $13 <= 60000 {print $3, $11, $13}' syslog.log
```
**2135 rows.** First row: `00:00:34 218.25.208.92 55721`

### 8. Top 3 invalid usernames
```
awk '$6 == "Failed" && $7 == "password" && $8 == "for" && $9 == "invalid" && $10 == "user" {print $11}' syslog.log | sort | uniq -c | sort -nr | head -n 3
```
```
     27 admin
      8 sysadmin
      8 pi
```
(sysadmin and pi tie at 8; the order between tied lines can differ on another system.)

### 9. Busiest 3 hours for failed passwords
```
awk '$6 == "Failed" && $7 == "password" && $8 == "for" {split($3, clock, ":"); print clock[1]}' syslog.log | sort | uniq -c | sort -nr | head -n 3
```
```
   1500 11
   1292 08
   1270 10
```

### 10. Distinct attacking IPs
```
awk '$6 == "Failed" && $7 == "password" && $8 == "for" {for (i = 10; i < NF; i++) if ($i == "from") {print $(i+1); break}}' syslog.log | sort -u | wc -l
```
**11**

### 11. Invalid users, port 40000–50000 (loop)
```
awk '$6 == "Failed" && $7 == "password" && $8 == "for" && $9 == "invalid" {for (i = 10; i < NF; i++) if ($i == "from" && $(i+2) == "port") {port = $(i+3) + 0; if (port >= 40000 && port <= 50000) print $3, $(i+1), port; break}}' syslog.log
```
**71 rows.** First row: `04:49:06 195.154.49.74 49849`

### 12. 182.100.67.59 root failures, 10:00–11:59
```
awk '$6 == "Failed" && $7 == "password" && $8 == "for" && $9 == "root" && $11 == "182.100.67.59" {split($3, clock, ":"); hour = clock[1] + 0; if (hour >= 10 && hour <= 11) print $0}' syslog.log | wc -l
```
**2065**

### 13. Accepted logins
```
awk '$6 == "Accepted" {print $3, $9, $11}' syslog.log
```
```
09:01:35 root 54.239.25.200
```
(Only one. It is a publickey login, not a password.)

### 14. Top 3 IPs for invalid-user attempts
```
awk '$6 == "Failed" && $7 == "password" && $8 == "for" && $9 == "invalid" && $10 == "user" {for (i = 12; i < NF; i++) if ($i == "from") {print $(i+1); break}}' syslog.log | sort | uniq -c | sort -nr | head -n 3
```
```
    141 41.223.57.47
     72 195.154.49.74
     17 208.109.54.40
```

### 15. Root-failure IPs ranked 4th to 6th
```
awk '$6 == "Failed" && $7 == "password" && $8 == "for" && $9 == "root" {print $11}' syslog.log | sort | uniq -c | sort -nr | head -n 6 | tail -n 3
```
```
     55 180.128.252.1
     11 159.122.220.20
      9 208.109.54.40
```

### 16. Distinct invalid usernames
```
awk '$6 == "Failed" && $7 == "password" && $8 == "for" && $9 == "invalid" && $10 == "user" {print $11}' syslog.log | sort -u | wc -l
```
**77**
