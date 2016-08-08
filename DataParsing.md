# Data parsing

Lets understand a bit more about the data we collected. We are using **NivelTool** soft to extract information.

* Use `grep "N1C1" 008.LOG | cut -d. -f4 | sort | uniq -c` to list commands used
  * `N1C1 W N 008; N1C1 PS` set sample average
    * this sets no of measurements to average before producing measurements
  * get Nivel sensor information - `N1C1 RB [A B D I]`, sensor offsets - `N1C1 RP [OX OY OT]`
  * reading is triggered by `N1C1 G A` command with the answer as `CxNx X:vz.zzz Y:vz.zzz T:vz.zz` where
    * X,Y - inclinations-cross and inclinations-length values in in mrad (0.001 rad)
    * T - temperature in °C (0.1)
    * [Nivel TechRef][TechRef]:
      * The NIVEL200 sensor detects inclinations at a rate of once a second. Before being displayed, these values are then corrected according to the correction factors
      * The temperature inside the NIVEL200 sensor is measured every 10 seconds
* `SUCCESS  Length` response is from [sniffer][Portmon].

cc | " | mrad | μrad
:-: |:-:| :-:  | :-:
1 | 0.324 | 1.570796E-3 | 1.570796
3.08641975 | 1 | 4.848136E-3 | 4.848136
636.61977 | 206.2648062 | 1 | 1000
0.63661977 | 0.206264806 | 0.001 | 1


## parsing it with python

**ParserSnifferData.py** is a python routine parsing every **.log* file in current dir. To create executable:

1. install [pyinstaller](https://github.com/pyinstaller/pyinstaller/) using ` pip install pyinstaller`
<s>2. [compile code](http://pyinstaller.readthedocs.io/en/latest/usage.html) `pyinstaller.exe --onefile --distpath ./ ParseSnifferData.py`</s>
4. run *compileBinary.bat*
3. run *ParseSnifferData.exe* to process logs
  * output is CSV file with time,X,Y,T columns
  * sample *Nivel220.log* from May 2016 [Wilford Suspension Bridge](https://en.wikipedia.org/wiki/Wilford_Suspension_Bridge) trials is provided.


## parsing it with Bash/cmd line

Another approach, now superseded by python code, is to use **bash**[^1] script below:

```
FOR /f %%F IN ('dir /b *.log') DO (
grep "C1N1 X" %%F | tr -s ' ' | cut -d" " -f1,2,7-9 | cut -d. -f1-4 | tr -s ' ' ',' > %%~nF.csv
)
```
This code can also be executed by running *ExtractNivel.bat*.



[^1]: The easiest way to run bash in windows is to install [cmder](http://cmder.net/). It allows to run bash from Windows cmd or run native bash environment inside Windows. It also looks nicer than *Cygwin* or native *cmd.exe*.

[TechRef]: https://github.com/DfAC/Nivel/blob/master/Docs/Nivel200_TechRef.pdf "Nivel200_TechRef"
[Portmon]: https://technet.microsoft.com/en-us/sysinternals/bb896644

