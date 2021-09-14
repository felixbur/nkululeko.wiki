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

In the 
```
[MODEL]
type = ...
```
you can insert/replace the value as "svm".
A full list of available ini file options should reside in the parent directory of the nkululeko distribution.

Next you need a main python file or jupyter notebook that runs the experiment, again, an initial version should come with the distribution ("my_experiment.py")

The nkululeko sources don't have to reside in the src folder where the main file is, you could state another path via sys.path.append(...)

But all in all it should run out-of-the-box and you would type, e.g. in a shell:
```
python my_experiment.py exp_emodb.ini
```
and the experiment should run.