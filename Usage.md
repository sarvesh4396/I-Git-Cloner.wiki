# Usage
    usage: clone.py [options]

       -n   --names              username
       -g   --graph              graph format (default bar)
       -o   --output             cloning path
       -t   --topics             topics to search
       -trl --rep_limit          search repository limit (default 30)
       --stats                   stats of particular profile.
       --onlystats               only stats of a profile.
       --wayback                 fetch profiles from searched topic repositries

### Usernames of account
Option: `-n` or `--names`

Pass a username or list of usernames separated by commas(,).

`python clone.py -n name1,name2`


### Specify Graph Format
Option: `-g` or `--graph` **|** Default: `bar`
Choices: `pie,bar`

Specify the type of graph between piechart and bar graph.

`python clone.py -n name1,name2 -g pie`


### Specify output directory
Option: `-o` or `--output` **|** Default: `username of target`

I-Git-Cloner saves the results in a directory named by the username of the target.
you can specify where it should save.

`python clone.py -n name1,name2 -o "mydir"`


### Search topics
Option: `-t` or `--topics`

Pass a topic or list of topics separated by commas(,).

`python clone.py -t topic1,topic2`


### Specify number of repositories
Option: `-trl` or `--rep_limit ` **|** Default: `30`

Specify the number of repositories it should search with a topic.
Keep the limit under 90 for better and problem-free results.

`python clone.py -t topic1,topic2 -trl 40`


### Statistics
Option: `--stats` **|** Default: `False`

Use this option to get the stats of a topic, repository, or profile. 

`python clone.py -n name1,name2 --stats`

`python clone.py -t topic1,topic2 --stats`


### Only Statistics
Option: `--onlystats` **|** Default: `False`

This option skips the repository cloning interface and generates stats directly. 
It should come in handy when your goal is to get statistics.

`python clone.py -n name1,name2 --onlystats`

`python clone.py -t topic1,topic2 --onlystats`


### **Notes**

Stats are stored in the directory :

`stats username` or
`stats topic name`


### Wayback Profiles
Option: `--wayback` **|** Default: `False`

This option gets statistics of profiles owning repositories of the specified topic.

`python clone.py -t topic1,topic2 --wayback`

