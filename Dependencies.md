## General
> There are some general dependencies which the package is based on. Run the command below and you should be good to go. 
  
:book: &nbsp; [General dependencies and CMU Sphinx guide](http://jrmeyer.github.io/asr/2016/01/08/Installing-CMU-Sphinx-on-Ubuntu.html)
  
<br>

### Requirements

* gcc
* automake
* autoconf
* libtool
* bison
* swig
* python-dev
* libpulse-dev
* pyaudio

  
<br>

```shell
sudo apt-get install gcc automake autoconf libtool bison swig python-dev libpulse-dev python-pyaudio
```
  
<br>

## PyNaoqi 

> Naoqi is needed to communicate with the robot, PyNaoqi is the SDK for python which we are using. If you need any other software or if something is not working. Try the link below.

:arrow_down: &nbsp;[Pepper Software Downloads](https://developer.softbankrobotics.com/us-en/downloads/pepper)  
:book: &nbsp; [Python SDK Documentation](http://doc.aldebaran.com/libqi/api/python/index.html)

```
echo "Installing Naoqi Python SDK"
wget https://developer.softbankrobotics.com/Software/Python/2.5.5/Linux/pynaoqi-python2.7-2.5.5.5-linux64.tar.gz
sudo tar --directory=/opt -xvf pynaoqi-python2.7-2.5.5.5-linux64.tar.gz
echo "export PYTHONPATH=${PYTHONPATH}:/opt/pynaoqi-python2.7-2.5.5.5-linux64/lib/python2.7/site-packages" | sudo tee -a ~/.bashrc
```
<br>
## CMU Sphinx (speech recognition)
> CMU Sphinx is a toolkit with a number of packages for different tasks and applications. We will use Pocketsphinx and Sphinxbase for speech recognition.

:book: &nbsp; [PocketSphinx guide by cmusphinx](https://cmusphinx.github.io/wiki/tutorialpocketsphinx/)
  
<br>
### Requirements

* Pocketsphinx — recognizer library written in C.
* Sphinxbase — support library required by Pocketsphinx

<br>
  
```shell
echo "Installing sphinxbase"
mkdir sphinx-source
cd sphinx-source
git clone https://github.com/cmusphinx/sphinxbase.git
cd sphinxbase
  
echo "Compiling and installing"
./autogen.sh
make
sudo make install
  
echo "Adding (/usr/local/lib) to library search path"
echo "/usr/local/lib" | sudo tee -a /etc/ld.so.conf
sudo ldconfig
  
echo "Check if computer is finding shared libraries"
ldconfig -p | grep local
  
echo "Sphinxbase installed"
cd ..
  
echo "Installing PocketSphinx"
git clone https://github.com/cmusphinx/pocketsphinx.git
cd pocketsphinx
  
echo "Compiling and installing"
./autogen.sh
make
sudo make install
  
echo "Updating search path (ldconfig)"
sudo ldconfig
  
echo "PocketSphinx installed"
```
  
<br>
## GStreamer (audio streaming framework)
> PocketSphinx support for the GStreamer streaming media framework. What this means is that the PocketSphinx decoder can be treated as an element in a media processing pipeline, specifically, one which filters audio into text.

:book: &nbsp; [GStreamer guide by cmusphinx](https://cmusphinx.github.io/wiki/gstreamer/)
  
<br>
### Requirements
* gstreamer-1.0.pc
* gstreamer-base-1.0.pc
* gstreamer-plugins-base-1.0.pc

<br>
:book: &nbsp; [Here is a full installation guide](https://gstreamer.freedesktop.org/documentation/installing/on-linux.html)
<br>
```
sudo apt-get install libgstreamer1.0-0 gstreamer1.0-plugins-base gstreamer1.0-plugins-good gstreamer1.0-plugins-bad gstreamer1.0-plugins-ugly gstreamer1.0-libav gstreamer1.0-doc gstreamer1.0-tools
```