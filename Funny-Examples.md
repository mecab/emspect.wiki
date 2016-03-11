Use GFM emoji code in terminal
-------------------------------

```bash
# Define a short-hand function in advance, typically in .bashrc
$ @() { emspect -g $1 -f "%C" }

# then use with `g`
$ echo `@ muscle``@ smiley``@ muscle` > "smiley_with_muscle.txt"
```

Car Chasers
------------

```bash
$ emspect place,car -f "%C" | xargs -I@ echo @ `emspect :dash: -f "%C"三三` | xargs
```
![car chasers in the terminal](https://c2.staticflickr.com/2/1648/24844099234_7b26b6f82c_b.jpg)

Product of Evils
==================

```bash
$ emspect evil -f "%C" | xargs | tr ' ' ',' | xargs -I@ sh -c "echo {@}{@}{@}" | sed -e "s/.+/a/"
```
