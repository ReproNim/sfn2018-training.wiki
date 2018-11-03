It would be good to list of all issues participants experienced during the course before we forget. If possible, we should add solution, comments or anything.

## VM
1. **Some OSX people (with good laptops) were complaining that the VM was working very slow.**

- Shutdown the VM
- Click on Settings -> Display
- Enable 3D acceleration
- Change Video RAM to 128 MB

2. **remind how to copy paste from presentations**

## Reproducibility Basics
0. **takes 4h instead of 1:45**

~~no known solution~~
proposed solution: do not divert into trying (and fail due to lack of time) to explain "git push"/collaborative workflows and other beauties of git

1. **`man` was not working (man: nothing appropriate)**

run `sudo mandb`

2. **can't find datalad**

be sure to move to proper environment: `source activate section2`

3. **can't find files when running bet inside tho container**

It's likely that people create data directory within other directory and the directory that they mount (using command from the presentation) does not exist

4. **git commands are not working**

probably didn't change directory after cloning

5. **can't install dataset**

too many people downloading at the same time?

6. **people can't build fsl image**

too many people doing the same thing; just use the image that is already in the VM
 

## FAIR Data
1. **can't find pynidm`**

you should be in section1 env: `source activate section1` (might have to `source deactivate` first)

2. **BIDS Validator complain when participants.tsv is created in emacs**

you have to remove  participants.tsv~

3. **warnings about lack of json file for participants**

you can just ignore


## Data Processing

1. **error when `datalad containers-add` (no dataset found)**
you are probably outside dotalad repo

## Statistics
