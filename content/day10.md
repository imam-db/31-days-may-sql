---
day: 10
title: "Build a Football League Table with SQL"
summary: "Turn 32 seasons of real Premier League results, one row per match, into a league table with points, goal difference, ranking with tie-breakers and a last-five form string, using a two-rows-per-match view, conditional aggregation and window functions."
teaser: "From 12,406 real Premier League results to a full table with tie-breakers and a last-five form column."
---

A league table looks like something an application has to maintain, but it can be computed from a single table of results, one row per match. The pieces are a view that gives every match two rows (one per team), conditional aggregation for wins, draws and losses, a window function for the ranking with tie-breakers, and a window function again for the last-five form string. The queries run on PostgreSQL 18. The MySQL differences are noted where they matter.

The data is every Premier League match from 1992/93 to 2023/24, the same file as in my earlier tutorial on Medium. Download it and the queries below run as printed: [premier-league-results-1992-2024.csv](https://31daymaysql.vvizh.com/data/premier-league-results-1992-2024.csv) (1.2 MB, 12,406 matches). It is also in the [GitHub repository](https://github.com/imam-db/31-days-may-sql/tree/main/public/data).

## The data

The file has one row per match:

```text
home_team,away_team,home_score,away_score,date,season,gameweek,stadium,city,attendance
Arsenal,Tottenham Hotspur,1,3,"Tue 11 May 1993, 19:45 BST",1992/93,38,Highbury,London,26393
```

The date is text with the weekday and kick-off time in it. Load the file as it is into a staging table, then copy it into a typed table. `\copy` is a psql command that reads the file on your machine, so run it from the folder where the CSV is saved:

```sql
CREATE TABLE raw_results (
    home_team  TEXT, away_team  TEXT,
    home_score INT,  away_score INT,
    date       TEXT, season     TEXT, gameweek INT,
    stadium    TEXT, city       TEXT, attendance TEXT
);

\copy raw_results FROM 'premier-league-results-1992-2024.csv' WITH (FORMAT csv, HEADER true);
```

```sql
CREATE TABLE matches (
    match_id    INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    season      TEXT NOT NULL,
    gameweek    INT  NOT NULL,
    match_date  DATE NOT NULL,
    home_team   TEXT NOT NULL,
    away_team   TEXT NOT NULL,
    home_score  INT  NOT NULL,
    away_score  INT  NOT NULL
);

INSERT INTO matches (season, gameweek, match_date, home_team, away_team, home_score, away_score)
SELECT season, gameweek,
       to_date(split_part(date, ', ', 1), 'Dy DD Mon YYYY'),   -- 'Tue 11 May 1993'
       home_team, away_team, home_score, away_score
FROM raw_results;

SELECT COUNT(*) AS matches, COUNT(DISTINCT season) AS seasons,
       MIN(match_date) AS first_match, MAX(match_date) AS last_match
FROM matches;
```

```result
 matches | seasons | first_match | last_match
---------+---------+-------------+------------
   12406 |      32 | 1992-08-15  | 2024-05-19
(1 row)
```

The match date is a real `DATE`, not the original text: text dates sort alphabetically, so `'Tue 11 May 1993'` would come after `'Sun 7 Nov 2004'`. In MySQL the conversion is `STR_TO_DATE(SUBSTRING_INDEX(date, ',', 1), '%a %e %b %Y')`. The gameweek is stored separately from the date, and what it means in this file matters later for the form column.

## Two rows per match

A match row says two things: for the home club it is goals for and against, for the away club the same numbers reversed. A league table is about clubs, so the first step is a view that returns one row per club per match:

```sql
CREATE VIEW team_matches AS
SELECT season, gameweek, match_date,
       home_team AS club, away_team AS opponent, 'home' AS venue,
       home_score AS goals_for, away_score AS goals_against,
       CASE WHEN home_score > away_score THEN 'W'
            WHEN home_score = away_score THEN 'D'
            ELSE 'L' END AS result
FROM matches
UNION ALL
SELECT season, gameweek, match_date,
       away_team, home_team, 'away',
       away_score, home_score,
       CASE WHEN away_score > home_score THEN 'W'
            WHEN away_score = home_score THEN 'D'
            ELSE 'L' END
FROM matches;
```

`UNION ALL`, not `UNION`: `UNION` would add a de-duplication step and could silently drop a genuine repeat, and no duplicates are expected here. The 12,406 matches become 24,812 rows. Arsenal's first five matches of 2023/24 look like this:

```sql
SELECT gameweek, match_date, venue, opponent, goals_for, goals_against, result
FROM team_matches
WHERE season = '2023/24' AND club = 'Arsenal'
ORDER BY match_date
LIMIT 5;
```

```result
 gameweek | match_date | venue |     opponent      | goals_for | goals_against | result
----------+------------+-------+-------------------+-----------+---------------+--------
        1 | 2023-08-12 | home  | Nottingham Forest |         2 |             1 | W
        2 | 2023-08-21 | away  | Crystal Palace    |         1 |             0 | W
        3 | 2023-08-26 | home  | Fulham            |         2 |             2 | D
        4 | 2023-09-03 | home  | Manchester United |         3 |             1 | W
        5 | 2023-09-17 | away  | Everton           |         1 |             0 | W
(5 rows)
```

The same unpivot idea applies whenever a row holds two parties: sender and receiver, buyer and seller, payer and payee.

## Counting results

Once each row is one club's experience of one match, the table is a `GROUP BY club`. Wins, draws and losses are conditional counts, and points follow from them:

```sql
SELECT club,
       COUNT(*)                                  AS p,
       COUNT(*) FILTER (WHERE result = 'W')      AS w,
       COUNT(*) FILTER (WHERE result = 'D')      AS d,
       COUNT(*) FILTER (WHERE result = 'L')      AS l,
       SUM(goals_for)                            AS gf,
       SUM(goals_against)                        AS ga,
       SUM(goals_for - goals_against)            AS gd,
       3 * COUNT(*) FILTER (WHERE result = 'W')
         + COUNT(*) FILTER (WHERE result = 'D')  AS pts
FROM team_matches
WHERE season = '2023/24'
GROUP BY club
ORDER BY pts DESC, gd DESC, gf DESC, club;
```

```result
          club           | p  | w  | d  | l  | gf | ga  | gd  | pts
-------------------------+----+----+----+----+----+-----+-----+-----
 Manchester City         | 38 | 28 |  7 |  3 | 96 |  34 |  62 |  91
 Arsenal                 | 38 | 28 |  5 |  5 | 91 |  29 |  62 |  89
 Liverpool               | 38 | 24 | 10 |  4 | 86 |  41 |  45 |  82
 Aston Villa             | 38 | 20 |  8 | 10 | 76 |  61 |  15 |  68
 Tottenham Hotspur       | 38 | 20 |  6 | 12 | 74 |  61 |  13 |  66
 Chelsea                 | 38 | 18 |  9 | 11 | 77 |  63 |  14 |  63
 Newcastle United        | 38 | 18 |  6 | 14 | 85 |  62 |  23 |  60
 Manchester United       | 38 | 18 |  6 | 14 | 57 |  58 |  -1 |  60
 West Ham United         | 38 | 14 | 10 | 14 | 60 |  74 | -14 |  52
 Crystal Palace          | 38 | 13 | 10 | 15 | 57 |  58 |  -1 |  49
 Brighton & Hove Albion  | 38 | 12 | 12 | 14 | 55 |  62 |  -7 |  48
 Everton                 | 38 | 13 |  9 | 16 | 40 |  51 | -11 |  48
 Bournemouth             | 38 | 13 |  9 | 16 | 54 |  67 | -13 |  48
 Fulham                  | 38 | 13 |  8 | 17 | 55 |  61 |  -6 |  47
 Wolverhampton Wanderers | 38 | 13 |  7 | 18 | 50 |  65 | -15 |  46
 Brentford               | 38 | 10 |  9 | 19 | 56 |  65 |  -9 |  39
 Nottingham Forest       | 38 |  9 |  9 | 20 | 49 |  67 | -18 |  36
 Luton Town              | 38 |  6 |  8 | 24 | 52 |  85 | -33 |  26
 Burnley                 | 38 |  5 |  9 | 24 | 41 |  78 | -37 |  24
 Sheffield United        | 38 |  3 |  7 | 28 | 35 | 104 | -69 |  16
(20 rows)
```

`COUNT(*) FILTER (WHERE ...)` is PostgreSQL and SQLite syntax (and standard SQL). The portable spelling, which also works in MySQL and SQL Server, is `SUM(CASE WHEN result = 'W' THEN 1 ELSE 0 END)`. One pass over the data replaces a separate query for each of wins, draws and losses.

Manchester United and Newcastle both have 60 points, and Brighton, Everton and Bournemouth all have 48. The order within those groups comes from tie-breakers. Everton's 48 and Nottingham Forest's 36 are also not what the official table shows; that comes up under "Checking the table".

## Positions and tie-breakers

The Premier League orders clubs by points, then goal difference, then goals scored. Head-to-head results come into play only for ties that survive those three, and this article does not model them. Other leagues order differently (La Liga looks at head-to-head first), so the tie-breakers are rules to be read from the competition, not something to hard-code from memory.

The ordering goes into the window function that numbers the rows:

```sql
WITH totals AS (
    SELECT club,
           SUM(goals_for)                         AS gf,
           SUM(goals_for - goals_against)         AS gd,
           3 * COUNT(*) FILTER (WHERE result = 'W')
             + COUNT(*) FILTER (WHERE result = 'D') AS pts
    FROM team_matches
    WHERE season = '2023/24'
    GROUP BY club
)
SELECT RANK() OVER (ORDER BY pts DESC, gd DESC, gf DESC) AS pos,
       club, pts, gd, gf
FROM totals
ORDER BY pos, club
LIMIT 12;
```

```result
 pos |          club          | pts | gd  | gf
-----+------------------------+-----+-----+----
   1 | Manchester City        |  91 |  62 | 96
   2 | Arsenal                |  89 |  62 | 91
   3 | Liverpool              |  82 |  45 | 86
   4 | Aston Villa            |  68 |  15 | 76
   5 | Tottenham Hotspur      |  66 |  13 | 74
   6 | Chelsea                |  63 |  14 | 77
   7 | Newcastle United       |  60 |  23 | 85
   8 | Manchester United      |  60 |  -1 | 57
   9 | West Ham United        |  52 | -14 | 60
  10 | Crystal Palace         |  49 |  -1 | 57
  11 | Brighton & Hove Albion |  48 |  -7 | 55
  12 | Everton                |  48 | -11 | 40
(12 rows)
```

Newcastle ranks above Manchester United on goal difference, +23 against -1. Brighton, Everton and Bournemouth are separated by goal difference too: -7, -11 and -13.

`RANK()` and `ROW_NUMBER()` differ when clubs are equal on every criterion. No season in the file ends with such a tie, but the table after the opening weekend of 2023/24 (11 to 14 August) is full of them. The query ranks all 20 clubs and then shows those on one point:

```sql
SELECT rank_pos, row_no, club, pts, gd, gf
FROM (
    SELECT RANK() OVER (ORDER BY pts DESC, gd DESC, gf DESC)              AS rank_pos,
           ROW_NUMBER() OVER (ORDER BY pts DESC, gd DESC, gf DESC, club)  AS row_no,
           club, pts, gd, gf
    FROM (
        SELECT club,
               SUM(goals_for)                         AS gf,
               SUM(goals_for - goals_against)         AS gd,
               3 * COUNT(*) FILTER (WHERE result = 'W')
                 + COUNT(*) FILTER (WHERE result = 'D') AS pts
        FROM team_matches
        WHERE season = '2023/24' AND match_date <= DATE '2023-08-14'
        GROUP BY club
    ) AS t
) AS r
WHERE pts = 1
ORDER BY row_no;
```

```result
 rank_pos | row_no |       club        | pts | gd | gf
----------+--------+-------------------+-----+----+----
        8 |      8 | Brentford         |   1 |  0 |  2
        8 |      9 | Tottenham Hotspur |   1 |  0 |  2
       10 |     10 | Bournemouth       |   1 |  0 |  1
       10 |     11 | Chelsea           |   1 |  0 |  1
       10 |     12 | Liverpool         |   1 |  0 |  1
       10 |     13 | West Ham United   |   1 |  0 |  1
(6 rows)
```

Brentford and Tottenham drew 2-2, so they are level on points, goal difference and goals scored, and `RANK()` puts both 8th. Liverpool, Bournemouth, Chelsea and West Ham all drew 1-1 and share 10th; there is no 9th. That is how real tables show clubs level on everything. `ROW_NUMBER()` has to separate them, and it can only do that by an arbitrary rule (here the club name). Without such a final column in the `ORDER BY`, the order of fully tied rows is whatever the executor happens to produce, so the position would be unstable between runs. Use `RANK()` unless the table must give each club a unique number.

## The form column

Form is the results of a club's last five matches, written like `WWDLW`. Number each club's matches from the most recent, keep the first five, and join their result letters in date order, oldest on the left and the latest on the right:

```sql
WITH ranked AS (
    SELECT club, result, match_date,
           ROW_NUMBER() OVER (PARTITION BY club ORDER BY match_date DESC) AS rn
    FROM team_matches
    WHERE season = '2023/24'
)
SELECT club,
       STRING_AGG(result, '' ORDER BY match_date) AS form
FROM ranked
WHERE rn <= 5
GROUP BY club
ORDER BY club;
```

```result
          club           | form
-------------------------+-------
 Arsenal                 | WWWWW
 Aston Villa             | WDLDL
 Bournemouth             | WWLLL
 Brentford               | WLDWL
 Brighton & Hove Albion  | LWDLL
 Burnley                 | WDLLL
 Chelsea                 | WWWWW
 Crystal Palace          | WDWWW
 Everton                 | WWDWL
 Fulham                  | LDDLW
 Liverpool               | LDWDW
 Luton Town              | LLDLL
 Manchester City         | WWWWW
 Manchester United       | DLLWW
 Newcastle United        | WWDLW
 Nottingham Forest       | LLWLW
 Sheffield United        | LLLLL
 Tottenham Hotspur       | LLWLW
 West Ham United         | LDLWL
 Wolverhampton Wanderers | LWLLL
(20 rows)
```

A plain `LIMIT 5` limits the whole result, not each club, so the window function does the per-club cut. (PostgreSQL has another way, `CROSS JOIN LATERAL (... ORDER BY ... LIMIT 5)`, which runs the limited subquery once per club.) In MySQL the aggregate is `GROUP_CONCAT(result ORDER BY match_date SEPARATOR '')`, and SQL Server 2017 and later has `STRING_AGG(result, '') WITHIN GROUP (ORDER BY match_date)`.

### Order by date, not by gameweek

A gameweek number looks like a clock but is not always one. Arsenal 5-0 Chelsea was scheduled for matchweek 29 in March 2024, postponed because of the FA Cup quarter-finals, and played on 23 April. In this file it is gameweek 34:

```sql
SELECT gameweek, match_date, home_team, away_team, home_score, away_score
FROM matches
WHERE season = '2023/24' AND home_team = 'Arsenal' AND away_team = 'Chelsea';
```

```result
 gameweek | match_date | home_team | away_team | home_score | away_score
----------+------------+-----------+-----------+------------+------------
       34 | 2024-04-23 | Arsenal   | Chelsea   |          5 |          0
(1 row)
```

So here the gameweek is the round in which a match was played, not the one it was scheduled for. The counts per gameweek show it: gameweek 29 has only the four matches that went ahead that weekend, and the rescheduled ones sit in later gameweeks.

```sql
SELECT gameweek, COUNT(*) AS matches, MIN(match_date) AS first_day, MAX(match_date) AS last_day
FROM matches
WHERE season = '2023/24' AND gameweek BETWEEN 28 AND 35
GROUP BY gameweek
ORDER BY gameweek;
```

```result
 gameweek | matches | first_day  |  last_day
----------+---------+------------+------------
       28 |      11 | 2024-03-09 | 2024-03-13
       29 |       4 | 2024-03-16 | 2024-03-17
       30 |      10 | 2024-03-30 | 2024-03-31
       31 |      10 | 2024-04-02 | 2024-04-04
       32 |      10 | 2024-04-06 | 2024-04-07
       33 |      10 | 2024-04-13 | 2024-04-15
       34 |      13 | 2024-04-20 | 2024-04-25
       35 |      11 | 2024-04-27 | 2024-05-02
(8 rows)
```

Before trusting either order, check it. This query looks for any match, in any season, played after a later gameweek had already started:

```sql
SELECT COUNT(*) AS out_of_order
FROM matches m
WHERE EXISTS (SELECT 1 FROM matches later
              WHERE later.season = m.season
                AND later.gameweek > m.gameweek
                AND later.match_date < m.match_date);
```

```result
 out_of_order
--------------
            0
(1 row)
```

In this file both orders agree. A source that keeps the original matchweek would put the 5-0 in gameweek 29, and a form string ordered by gameweek would place Arsenal's latest win five matches too early. Ordering by date gives the right answer with either kind of source, which is why the form query uses `match_date`.

## Assembling it into a function

Season, a cut-off date and a home/away filter are the three things a table page usually offers. In PostgreSQL a SQL function with default parameters covers them, and MySQL would use a stored procedure for the same job. The cut-off is a date, not a gameweek, so that a rescheduled match counts only once it has been played.

```sql
CREATE FUNCTION standings(
    p_season TEXT,
    p_as_of  DATE DEFAULT NULL,    -- NULL: the whole season
    p_venue  TEXT DEFAULT NULL     -- NULL: all matches, or 'home' / 'away'
)
RETURNS TABLE (pos BIGINT, club TEXT, p BIGINT, w BIGINT, d BIGINT, l BIGINT,
               gf BIGINT, ga BIGINT, gd BIGINT, pts BIGINT, form TEXT)
LANGUAGE sql STABLE AS $$
    WITH tm AS (
        SELECT t.*
        FROM team_matches t
        WHERE t.season = p_season
          AND (p_as_of IS NULL OR t.match_date <= p_as_of)
          AND (p_venue IS NULL OR t.venue = p_venue)
    ),
    totals AS (
        SELECT tm.club,
               COUNT(*)                                  AS p,
               COUNT(*) FILTER (WHERE tm.result = 'W')   AS w,
               COUNT(*) FILTER (WHERE tm.result = 'D')   AS d,
               COUNT(*) FILTER (WHERE tm.result = 'L')   AS l,
               SUM(tm.goals_for)                         AS gf,
               SUM(tm.goals_against)                     AS ga,
               SUM(tm.goals_for - tm.goals_against)      AS gd,
               3 * COUNT(*) FILTER (WHERE tm.result = 'W')
                 + COUNT(*) FILTER (WHERE tm.result = 'D') AS pts
        FROM tm
        GROUP BY tm.club
    ),
    ranked AS (
        SELECT tm.club, tm.result, tm.match_date,
               ROW_NUMBER() OVER (PARTITION BY tm.club ORDER BY tm.match_date DESC) AS rn
        FROM tm
    ),
    recent AS (
        SELECT r.club, STRING_AGG(r.result, '' ORDER BY r.match_date) AS form
        FROM ranked r
        WHERE r.rn <= 5
        GROUP BY r.club
    )
    SELECT RANK() OVER (ORDER BY t.pts DESC, t.gd DESC, t.gf DESC),
           t.club, t.p, t.w, t.d, t.l, t.gf, t.ga, t.gd, t.pts, r.form
    FROM totals t
    JOIN recent r ON r.club = t.club
    ORDER BY 1, t.club
$$;
```

The full 2023/24 table:

```sql
SELECT * FROM standings('2023/24');
```

```result
 pos |          club           | p  | w  | d  | l  | gf | ga  | gd  | pts | form
-----+-------------------------+----+----+----+----+----+-----+-----+-----+-------
   1 | Manchester City         | 38 | 28 |  7 |  3 | 96 |  34 |  62 |  91 | WWWWW
   2 | Arsenal                 | 38 | 28 |  5 |  5 | 91 |  29 |  62 |  89 | WWWWW
   3 | Liverpool               | 38 | 24 | 10 |  4 | 86 |  41 |  45 |  82 | LDWDW
   4 | Aston Villa             | 38 | 20 |  8 | 10 | 76 |  61 |  15 |  68 | WDLDL
   5 | Tottenham Hotspur       | 38 | 20 |  6 | 12 | 74 |  61 |  13 |  66 | LLWLW
   6 | Chelsea                 | 38 | 18 |  9 | 11 | 77 |  63 |  14 |  63 | WWWWW
   7 | Newcastle United        | 38 | 18 |  6 | 14 | 85 |  62 |  23 |  60 | WWDLW
   8 | Manchester United       | 38 | 18 |  6 | 14 | 57 |  58 |  -1 |  60 | DLLWW
   9 | West Ham United         | 38 | 14 | 10 | 14 | 60 |  74 | -14 |  52 | LDLWL
  10 | Crystal Palace          | 38 | 13 | 10 | 15 | 57 |  58 |  -1 |  49 | WDWWW
  11 | Brighton & Hove Albion  | 38 | 12 | 12 | 14 | 55 |  62 |  -7 |  48 | LWDLL
  12 | Everton                 | 38 | 13 |  9 | 16 | 40 |  51 | -11 |  48 | WWDWL
  13 | Bournemouth             | 38 | 13 |  9 | 16 | 54 |  67 | -13 |  48 | WWLLL
  14 | Fulham                  | 38 | 13 |  8 | 17 | 55 |  61 |  -6 |  47 | LDDLW
  15 | Wolverhampton Wanderers | 38 | 13 |  7 | 18 | 50 |  65 | -15 |  46 | LWLLL
  16 | Brentford               | 38 | 10 |  9 | 19 | 56 |  65 |  -9 |  39 | WLDWL
  17 | Nottingham Forest       | 38 |  9 |  9 | 20 | 49 |  67 | -18 |  36 | LLWLW
  18 | Luton Town              | 38 |  6 |  8 | 24 | 52 |  85 | -33 |  26 | LLDLL
  19 | Burnley                 | 38 |  5 |  9 | 24 | 41 |  78 | -37 |  24 | WDLLL
  20 | Sheffield United        | 38 |  3 |  7 | 28 | 35 | 104 | -69 |  16 | LLLLL
(20 rows)
```

The top of the table on 14 April 2024, with the title race still open. Aston Villa have played 33 matches and the clubs around them 32; rescheduled matches show up as games in hand in the `p` column:

```sql
SELECT pos, club, p, pts, gd, form FROM standings('2023/24', DATE '2024-04-14') WHERE pos <= 6;
```

```result
 pos |       club        | p  | pts | gd | form
-----+-------------------+----+-----+----+-------
   1 | Manchester City   | 32 |  73 | 44 | DDWWW
   2 | Arsenal           | 32 |  71 | 49 | WDWWL
   3 | Liverpool         | 32 |  71 | 41 | DWWDL
   4 | Aston Villa       | 33 |  63 | 19 | DWLDW
   5 | Tottenham Hotspur | 32 |  60 | 16 | LWDWL
   6 | Newcastle United  | 32 |  50 | 17 | LWDWW
(6 rows)
```

Home and away tables use the venue filter:

```sql
SELECT pos, club, p, w, d, l, pts, form FROM standings('2023/24', NULL, 'home') WHERE pos <= 5;
```

```result
 pos |       club       | p  | w  | d | l | pts | form
-----+------------------+----+----+---+---+-----+-------
   1 | Liverpool        | 19 | 15 | 3 | 1 |  48 | WWLWW
   2 | Manchester City  | 19 | 14 | 5 | 0 |  47 | DWWWW
   3 | Arsenal          | 19 | 15 | 2 | 2 |  47 | WLWWW
   4 | Newcastle United | 19 | 12 | 4 | 3 |  40 | WDWWD
   5 | Aston Villa      | 19 | 12 | 4 | 3 |  40 | WDWDD
(5 rows)
```

```sql
SELECT pos, club, p, w, d, l, pts, form FROM standings('2023/24', NULL, 'away') WHERE pos <= 5;
```

```result
 pos |       club        | p  | w  | d | l | pts | form
-----+-------------------+----+----+---+---+-----+-------
   1 | Manchester City   | 19 | 14 | 2 | 3 |  44 | WWWWW
   2 | Arsenal           | 19 | 13 | 3 | 3 |  42 | DWWWW
   3 | Liverpool         | 19 |  9 | 7 | 3 |  34 | DWLDD
   4 | Aston Villa       | 19 |  8 | 4 | 7 |  28 | DLWLL
   5 | Tottenham Hotspur | 19 |  7 | 6 | 6 |  27 | DLLLW
(5 rows)
```

The form column of a filtered table covers the last five matches inside the filter, so the home table's form is the last five home matches. That matches what sites show for home and away tables.

## Checking the table

A table built by aggregation can be audited against invariants that must hold. Goals scored equal goals conceded across the league, wins equal losses, and total points equal three per decided match plus two per draw:

```sql
SELECT SUM(gf) = SUM(ga) AS goals_balance,
       SUM(w) = SUM(l)   AS results_balance,
       SUM(pts) = (SELECT 3 * COUNT(*) FILTER (WHERE home_score <> away_score)
                        + 2 * COUNT(*) FILTER (WHERE home_score =  away_score)
                   FROM matches WHERE season = '2023/24') AS points_balance
FROM standings('2023/24');
```

```result
 goals_balance | results_balance | points_balance
---------------+-----------------+----------------
 t             | t               | t
(1 row)
```

These checks catch a lot but not everything: a match loaded twice still balances. Two more checks run over every season at once. At the end of a season every club has played the same number of matches, and the league has 22 clubs (until 1994/95) or 20. A misspelled club name would break both. The query returns the seasons that fail:

```sql
SELECT s.season, COUNT(*) AS clubs, MIN(t.p) AS min_played, MAX(t.p) AS max_played
FROM (SELECT DISTINCT season FROM matches) AS s
CROSS JOIN LATERAL standings(s.season) AS t
GROUP BY s.season
HAVING MIN(t.p) <> MAX(t.p) OR COUNT(*) NOT IN (20, 22)
ORDER BY s.season;
```

```result
 season  | clubs | min_played | max_played
---------+-------+------------+------------
 2012/13 |    20 |         36 |         40
(1 row)
```

One season fails. In 2012/13 some clubs have 36 matches and others 40, which cannot happen in a 38-game season. Each pairing of home and away club should appear once per season, so duplicates are easy to look for:

```sql
SELECT season, COUNT(*) AS repeated_fixtures,
       MIN(gameweek) AS from_gw, MAX(gameweek) AS to_gw
FROM (SELECT season, home_team, away_team, MIN(gameweek) AS gameweek
      FROM matches
      GROUP BY season, home_team, away_team
      HAVING COUNT(*) > 1) AS dup
GROUP BY season;
```

```result
 season  | repeated_fixtures | from_gw | to_gw
---------+-------------------+---------+-------
 2012/13 |                20 |      31 |    33
(1 row)
```

Twenty matches from gameweeks 31 to 33 are in the file twice. The season still has 380 rows, so 20 other matches are missing, and a row count alone would not have noticed. This is a real fault in the file, not one planted for the example: the results were downloaded page by page, 20 matches to a page, and one page came back twice. Dropping the repeated rows is easy, but the missing results are not in the file at all, so the 2012/13 table computed from it is wrong. A `UNIQUE (season, home_team, away_team)` constraint on `matches` would have rejected the load instead of letting it through. The other 31 seasons pass, including 2023/24.

What the results cannot show is a decision made off the pitch. In 2023/24 Everton were deducted 8 points and Nottingham Forest 4 for breaking the league's financial rules, so the official table differs from the one computed above. Deductions are data like any other, so they get a table of their own:

```sql
CREATE TABLE point_deductions (
    season TEXT NOT NULL,
    club   TEXT NOT NULL,
    points INT  NOT NULL,
    PRIMARY KEY (season, club)
);

INSERT INTO point_deductions VALUES
    ('2023/24', 'Everton', 8),
    ('2023/24', 'Nottingham Forest', 4);

SELECT pos, club, on_pitch, deducted, pts
FROM (
    SELECT RANK() OVER (ORDER BY s.pts - COALESCE(d.points, 0) DESC, s.gd DESC, s.gf DESC) AS pos,
           s.club, s.pts AS on_pitch, COALESCE(d.points, 0) AS deducted,
           s.pts - COALESCE(d.points, 0) AS pts
    FROM standings('2023/24') AS s
    LEFT JOIN point_deductions AS d ON d.season = '2023/24' AND d.club = s.club
) AS official
WHERE pos >= 11
ORDER BY pos;
```

```result
 pos |          club           | on_pitch | deducted | pts
-----+-------------------------+----------+----------+-----
  11 | Brighton & Hove Albion  |       48 |        0 |  48
  12 | Bournemouth             |       48 |        0 |  48
  13 | Fulham                  |       47 |        0 |  47
  14 | Wolverhampton Wanderers |       46 |        0 |  46
  15 | Everton                 |       48 |        8 |  40
  16 | Brentford               |       39 |        0 |  39
  17 | Nottingham Forest       |       36 |        4 |  32
  18 | Luton Town              |       26 |        0 |  26
  19 | Burnley                 |       24 |        0 |  24
  20 | Sheffield United        |       16 |        0 |  16
(10 rows)
```

Everton finish 15th on 40 points and Forest 17th on 32, as in the official table, and Forest stay up by six points over Luton. The deduction is applied to the final points before ranking, so the window function ranks the official totals, not the results on the pitch.

## One pass over the table

The `UNION ALL` view reads `matches` twice. When that matters, a `LATERAL` join to a `VALUES` list produces both rows of each match in a single read:

```sql
SELECT t.club, SUM(t.goals_for) AS gf, SUM(t.goals_against) AS ga
FROM matches m
CROSS JOIN LATERAL (VALUES (m.home_team, m.home_score, m.away_score),
                           (m.away_team, m.away_score, m.home_score)) AS t(club, goals_for, goals_against)
WHERE m.season = '2023/24'
GROUP BY t.club
ORDER BY gf DESC
LIMIT 5;
```

```result
       club       | gf | ga
------------------+----+----
 Manchester City  | 96 | 34
 Arsenal          | 91 | 29
 Liverpool        | 86 | 41
 Newcastle United | 85 | 62
 Chelsea          | 77 | 63
(5 rows)
```

These are the same goal totals as in the table above. Here the season filter leaves 380 of the 12,406 rows; for a query over all 32 seasons the single read halves the work on `matches`. In MySQL the usual form is the `UNION ALL`.

## In short

- Load the file into a staging table as text, then convert into typed columns: a date stored as text sorts wrongly.
- Give each match two rows, one per team, with goals for and against reversed. Everything else is then a plain `GROUP BY club`.
- Count outcomes with `COUNT(*) FILTER (WHERE ...)` or `SUM(CASE ...)`; derive points from the counts.
- Position is a window function over the tie-breaker columns; use `RANK()` so that clubs level on every criterion share a position.
- Form needs "last five per club": number rows per club in descending date order, filter, then `STRING_AGG` in ascending order. Order by date, not gameweek.
- Check the result against invariants, including equal games played in every season: on this file that check finds 20 matches loaded twice in 2012/13.
- Keep off-pitch decisions such as point deductions in their own table.
