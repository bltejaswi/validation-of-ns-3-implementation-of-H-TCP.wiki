<b>steps :</b><br>
->Required packages for DCE:<br>
sudo apt install cmake cvs git bzr unrar p7zip-full autoconf build-essential bison flex g++ libc6 <br>
sudo apt install libc6-amd64 libdb-dev libexpat1-dev libpcap-dev libssl-dev python-dev python-pygraphviz <br>
sudo apt install python-pygoocanvas  python-setuptools qt4-dev-tools<br>
->Clone the bake:<br>
hg clone http://code.nsnam.org/bake bake<br>
->Environment Variables:<br>
export BAKE_HOME=`pwd`/bake<br>
export PATH=$PATH:$BAKE_HOME<br>
export PYTHONPATH=$PYTHONPATH:$BAKE_HOME<br>
->Create a folder dce: This folder will contain ns-3-dce source code.<br>
mkdir dce<br>
cd dce<br>
->Configure DCE:<br>
bake.py configure -e dce-linux-dev<br>
->Download and build ns-3-dce:<br>
bake.py download -v<br>
bake.py build -v <br>


 <b>Errors faced:</b><br>
* chmod=0755 error-Error because of the python versions.As chmod=0755 is not supported in python 3.As we had multiple python versions we modified two files bake.py in bake folder and waf file in ns-3-dce folder.
Changed the first line of these two files as #!/usr/bin/env python to #!usr/bin/env python2.7 and build the DCE. 
* Waf: The wscript in '/home/dell/Desktop/dce/dce-linux-1.10/source/ns-3-dce' is unreadable.<br>
* Unable to install in ubuntu 18.04<br>
* Finally we installed it through gsoc.
