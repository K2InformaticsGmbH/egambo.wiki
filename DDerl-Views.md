DDerl is a database browser which also serves as a management tool for egambo.
The tool is view based and can use SQL enhanced with Erlang specific data types and operations.
DDerl gives access to the imem in-memory data tables where game types are stored and the played games with their playing history.
Important items of the egambo data are presented as views. This includes operations on the data. These predefined views were created by the system user and are accessible to all player accounts:

ddAccount
ddConfig
ddRole
egambo.create(GameType,Cnt,OpponentAcc)
egambo.create(GameType,Cnt,OpponentAcc,OwnerAcc)
egambo.egGame
egambo.egGame.Playing
egambo.egGame.Recent
egambo.egGame.Sampler(GameType)
egambo.egGame.Unfinished
egambo.egGame.Width13
egambo.egGame.Width15
egambo.egGame.Width19
egambo.egGame.Width3
egambo.egGame.Width4
egambo.egGame.Width5
egambo.egGame.Width6
egambo.egGame.Width7
egambo.egGame.Width8
egambo.egGame.Width9
egambo.egGameCategory
egambo.egGameMsg
egambo.egGameMsg.Recent
egambo.egGameType
egambo.play(GameId,CellAtom)
egambo.play(GameId,CellInt)
egambo.play_all(GameId,CellAtom)
egambo.play_all(GameId,CellInt)
egambo.result(GameId)
egambo.resume(GameId)
egambo.start(GameType)
egambo.start(GameType,OpponentAcc)