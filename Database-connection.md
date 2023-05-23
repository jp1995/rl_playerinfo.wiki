The script has built in functionality to dump the collected player data into a database.

To do this, set up your database, configure `db_connect.py` to your liking and uncomment the relevant lines in the `main` function of `rlpi.py`.

```python
def main(self):
    ...
    if gameInfo['Match']['isRanked'] == 1:
        self.handleDBdata(self.api_resps)
```

NOTE:

The database push has a check to only do it for ranked game modes. This can be removed if you want to log casual games as well, but that can currently result in duplicate entries of players as one player leaves, a new player joins and all players are pushed into the database again. I could (and should) write more code to account for that, but I don't care much for casual logs and I haven't got around to it yet.