# From issue for updating pipy setup

@joha2  the simplest way I know is conda. But conda also has it's difficulties. In case you want to try it:
- install miniconda (3.6)
- during install conda asks if it should add a entry in bashrc (accept that and afterwards replace the entry with something like this: (this makes sure conda is really totally seperated from the system and only gets activated if you type `initConda`)

`alias initConda='export PATH="/home/lo/conda/bin:$PATH"'

for ubuntu18.04 you will also need to add a hack to get a useable freecad:
`alias initConda='export QT_STYLE_OVERRIDE=gtk2&&export PATH="/home/lo/conda/bin:$PATH"'`

then start a new terminal and type:
`initConda`

and create a new environment with freecad:
`conda create -n freecad freecad scipy sympy pyyaml -c conda-forge`

(as you can see, you can add several packages which should be part of the environment. This can be done also later with pip, but conda is the saver way to get more difficult dependencies installed)

once that is done the commands to activate that environment are printed. Once the freecad-env is actiavted start freecad with `FreeCAD`. I guess this should be all.

to install and try pyrate, best install it with pip pip works for conda-environments like it does for your system. So you won't touch the system installed python-packages... you can also install scipy, sympy,


------------------------------------------------------------------------------------------------

I also tested with py3 and found some obvious problems. Maybe you can have a look: https://github.com/joha2/pyrate/pull/38



# Implementation of Coordinate Systems
Coordinate and Field Sample stuff goes here
The following functionality of the local coordinate systems gives the opportunity to create connected parts by implementing them as childs of others. All with the same color are parent and child compared to the upper level.
![cosy1](https://cloud.githubusercontent.com/assets/12564815/19412519/aaca63ca-9318-11e6-84d3-23cddbde6009.png)
![cosy2](https://cloud.githubusercontent.com/assets/12564815/19412520/aacfa394-9318-11e6-813a-70b215059202.png)
![cosy3](https://cloud.githubusercontent.com/assets/12564815/19412521/aad85994-9318-11e6-82c9-1727af5374b2.png)
![cosy4](https://cloud.githubusercontent.com/assets/12564815/19412522/aada7e54-9318-11e6-9412-4699c774d57e.png)

# Implementation of Field Sampling
As it is well known parts of the performance of an optical system depend on the sampling of the field points.
Pyrate (GUI part) now supports reading and writing text files for an appropriate field point sampling.

![Pyrate system with 20 field points](https://cloud.githubusercontent.com/assets/12564815/20868818/1c4fcd32-ba65-11e6-92c5-370449155fe6.png)

It ~~would be nice if~~ is nice that we ~~had~~ have a dialog which let you choose which kind of field sampling you want. E.g. one can think of standard bilinear sampling, randomly distributed sampling, standard circular sampling, circular sampling with area weighted distances, random sampling with a certain distribution density and so on. Comments and suggestions would be nice. :-)

![Pyrate system with 100 circular field points](https://cloud.githubusercontent.com/assets/12564815/21287091/7c56f076-c464-11e6-9cf9-5d623be63db6.png)
