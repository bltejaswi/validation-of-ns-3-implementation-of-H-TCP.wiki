<b>steps :</b><br>
sudo apt install cmake cvs git bzr unrar p7zip-full autoconf build-essential bison flex g++ libc6 <br>
sudo apt install libc6-amd64 libdb-dev libexpat1-dev libpcap-dev libssl-dev python-dev python-pygraphviz <br>
sudo apt install python-pygoocanvas  python-setuptools qt4-dev-tools<br>


 
* chmod=0755 error-Error because of the python versions.As chmod=0755 is not supported in python 3.As we had multiple python versions we modified two files bake.py in bake folder and waf file in ns-3-dce folder.
Changed the first line of these two files as #!/usr/bin/env python to #!usr/bin/env python2.7 and build the DCE. 
* Waf: The wscript in '/home/dell/Desktop/dce/dce-linux-1.10/source/ns-3-dce' is unreadable.
* Finally we installed it through gsoc.
