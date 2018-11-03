It would be good to list of all issues participants experienced during the course before we forget. If possible, we should add solution, comments or anything.

## General issues and suggestions
1. **more connections between components, full data analysis**

2. **IMO (dj) we should provide more suggestions what people (often young scientist) can try to change in preparing protocols, scanner standards, HPC software, etc.**

3. **Gordon presentation was very useful!!**

people really enjoyed it, they also liked the "small steps" approach, felt less hopeless

4. **check copy/paste from all pdfs**

5. **we need 2 days!**

we proved it! it's pretty reproducible finding ;-) we even check with similar dataset (i.e. participants) and similar env/software (i.e. various locations and instructors)

or we have to rethink the content 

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

7. **qst. about containers vs images**

think about better explanation
 

## FAIR Data
1. **can't find pynidm`**

you should be in section1 env: `source activate section1` (might have to `source deactivate` first)

2. **BIDS Validator complain when participants.tsv is created in emacs**

you have to remove  participants.tsv~

3. **warnings about lack of json file for participants**

you can just ignore

4. **BIDS part confusing, people asked for extra session about data converter**

Satra had the heudiconv presentation

## Data Processing

1. **error when `datalad containers-add` (no dataset found)**
you are probably outside dotalad repo

2. **reproin** part too fast or to complex (?)**

requires review the following day (?) 

3. **should we have an example how to control sensitive data?**

just to show ht git-annex/ datalad can help controlling your data and publishing only subset.
Dave Kennedy gave a nice example of using it when you publish a paper (i.e. convincing people that they can share the data without worrying about publishing sensitive data)

4. **error when datalad run (unsaved modification present)**

datalad refuses to run when there are already some unsaved "datalad modification". we failed yesterday to stash/reset the state, so we run `datalad save` first and it was fine. 

you can also run `datalad run --explicite` (so datalad knows what to do, but previous modifications still present)

## Statistics

1. **half of the group didn't have experience with jupyter notebook** 

2. **some exercise that people can type might be useful**

we can use exercise2 plugin to include solution