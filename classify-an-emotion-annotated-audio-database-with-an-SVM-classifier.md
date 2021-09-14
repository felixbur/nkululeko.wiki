I guess one of the most easy to obtain emotional speech databases is the Berlin Emodb.

here's a [blog post on how to store this on your system.](http://blog.syntheticspeech.de/2021/08/10/get-all-information-from-emodb/)

After having installed nkululeko on your system, you'd set up an ini file for your experiment.
There should already be one called "exp_emodb.ini" or similar.

Open the file in an editor, and edit at least the entry where it says
```
emodb = <path to database>
```
and fill it with the (absolute or relative) path to where the emodb is on your system.

The
``` 
root = <path to root>
``` 
denotes the parent folder of the experiment, the folder name will be the "name" entry of the experiment. 