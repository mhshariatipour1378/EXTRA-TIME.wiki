# FIFA 2021 API doc

## Top players 

 \/?Best=$who&nume=$x 
* $who [Player,GK,Defender,Midfielder,Attacker,Young]
* $x is Optional [1 2 3 ...] default=10
### example
* [/?Best=GK](http://nabzsalamati.ir/FIFA/?Best=GK)  Returns information on the top 10 goalkeepers
* [/?Best=Young&num=3](http://nabzsalamati.ir/FIFA/?Best=Young&num=3) Returns information on the top 3 players under 23 years old
***
## Information of each player

 \/?playerId=:id
* :id 
### example
* [/?playerId=2](http://nabzsalamati.ir/FIFA/?playerId=2) Gives the information of the player whose id is 2
***
## Search players

 \/?Name=$name&Age=$l,$h&Club=$club&OVA=$l,$h&Position=$position&Sort=$x&Page=$p
* Name $name is string 
* Age $l and $h is numberic 
* Club $club is string
* OVA $l and $h is numberic 
* Position $position is [Attacker Midfielder Defender GK]
* Sort $x is [1 2 3 4] default=1
1. OVA SORT_DESC 
2. OVA SORT_ASC 
3. Age SORT_DESC 
4. Age SORT_ASC 
* Page $p is numberic for pagination default=1

### example
* [/?Club=Milan&Age=20,24](http://nabzsalamati.ir/FIFA/?Club=Milan&Age=20,24) Milan 20- to 24-year-olds' information is sorted by DESC

