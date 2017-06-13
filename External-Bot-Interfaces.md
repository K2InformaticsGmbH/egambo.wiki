External bot clients should be able to play efficiently over a fast binary interface. This is work in progress. 

A TCP based transport layer should handle JSON formatted payloads for the following scenarios:
* commands (create, start, accept, play, resume, give_up, propose_tie, accept_tie, etc.) from client to egambo server
* responses (ok, ScalarResult, ResultList, {error, Reason}) from egambo server to client
* notifications (game intermediate/final state changes) from egambo server to client

All three types of messages are represented by JSON objects {..} for which the format will be defined on a separate WIKI page. 

One account (bot player) should have only one TCP connection to the game server but be able to handle many games and operations asynchronously and in parallel over the same wire. For this to work, game related commands, responses and notification will always have a GameID included.

Individual JSON messages (commands/responses/notifications) can be concatenated on the transport layer into a continuous stream because the receiver knows how to parse the stream into individual JSON objects {..}{..}{..}.  

Users who want to let play different versions of their external bots against each other must register their bots under different names. It might be helpful to name the bot accounts by including a software version. Like this, the game server can compare the playing strengths of different versions without ambiguity. Other players can also clearly identify against whom they want to play.

It is the wish and the goal of the egambo server that strong external bot clients are available for playing more than just occasionally. They should offer themselves to be challenged by humans and other bots. The benefit will be, that everyone can learn from the games played by strong players (humans and bots). The played games are publicly available and can be used to train humans or their bots.

The plan is to provide a managed egambo server for anyone to register, play and learn sometime in the second semester of 2017.
