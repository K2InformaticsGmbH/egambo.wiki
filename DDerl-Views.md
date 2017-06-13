# DDerl Views and Game Management

DDerl is a database browser which also serves as a management tool for egambo.
The tool is based on views and can use SQL in combination with Erlang specific data types and operations.
DDerl gives access to the imem in-memory data tables where game types are stored and the played games with their playing history.
Important items of the egambo data are presented as views. This includes operations (stored procedures) on the data. These predefined views were created by the system user and are accessible to all player accounts:

### ddAccount 
Table of Player accounts and internal bot accounts
### ddConfig
System Configuration
### ddRole
Roles and permissions granted to accounts
### egambo.create(GameType,Cnt,OpponentAcc)
Create a number(Cnt) of games owned by the logged in user playing against a given account (which can be a bot or another connected account). The system account cannot play, nor use this command. No match making is attempted for game offerings of the opponent. New games are unconditionally created. If the opponent is a bot, playing starts immediately and in parallel for all games. 
### egambo.create(GameType,Cnt,OpponentAcc,OwnerAcc)
Create a number (Cnt) of games owned by OwnerAcc (integer) playing against OpponentAcc. If both players are bots, all games are played to completion.
### egambo.egGame
View of all games played so far. Use filter functions to pick only a subset of games.
### egambo.egGame.Playing
List of all games in playing state
### egambo.egGame.Recent
List of recently created games. Modify the SQL to change the time frame.
### egambo.egGame.Sampler(GameType)
View with one column giving a sample move information. This can be used to train a bot.


* egambo.egGame.Unfinished
* egambo.egGame.Width13
* egambo.egGame.Width15
* egambo.egGame.Width19
* egambo.egGame.Width3
* egambo.egGame.Width4
* egambo.egGame.Width5
* egambo.egGame.Width6
* egambo.egGame.Width7
* egambo.egGame.Width8
* egambo.egGame.Width9
* egambo.egGameCategory
* egambo.egGameMsg
* egambo.egGameMsg.Recent
* egambo.egGameType
* egambo.play(GameId,CellAtom)
* egambo.play(GameId,CellInt)
* egambo.play_all(GameId,CellAtom)
* egambo.play_all(GameId,CellInt)
* egambo.result(GameId)
* egambo.resume(GameId)
* egambo.start(GameType)
* egambo.start(GameType,OpponentAcc)