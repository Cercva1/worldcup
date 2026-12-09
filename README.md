# World Cup Database

A small ETL job in Bash. `insert_data.sh` reads every World Cup match since 2014 from `games.csv`, adds each team once, and loads all games into PostgreSQL. `queries.sh` then answers questions about the data.

Part of the **freeCodeCamp Relational Database certification**, which I completed in June 2026. The other projects: [universe](https://github.com/Cercva1/universe) · [worldcup](https://github.com/Cercva1/worldcup) · [salon](https://github.com/Cercva1/salon) · [periodic_table](https://github.com/Cercva1/periodic_table) · [number_guess](https://github.com/Cercva1/number_guess)

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)

## Files

- `games.csv` · raw match data (year, round, winner, opponent, goals)
- `insert_data.sh` · loads teams and games into the database, without duplicates
- `queries.sh` · analysis queries (total goals, averages, winners, and more)
- `worldcup.sql` · database dump (`teams`, `games`)

## Run it

```bash
psql -U postgres < worldcup.sql
./insert_data.sh
./queries.sh
```

## What I practised

- Extract, transform and load from CSV with a Bash loop
- Looking up or inserting dimension rows (teams) before inserting fact rows (games)
- Aggregations, `JOIN`s, `GROUP BY` and subqueries

---

Made by **George Tsertsvadze** · [Portfolio](https://cercva1.github.io) · [LinkedIn](https://www.linkedin.com/in/george-tsertsvadze-9334b8350/)
