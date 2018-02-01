## Test-Computer
> Stream audio from computer using pyaudio and use pocketsphinx to recognize sentences.  

For more details and possible updates on this test visit [UTNuclearRoboticsPublic](https://github.com/UTNuclearRoboticsPublic/pocketsphinx) where I took it from.

```
roslaunch test_speech_computer.launch
```
<br>  

## Test-Pepper
> Stream audio from pepper and play it on computer using pyaudio.  

For more details (if you know japanese or google translate) visit [this page](http://www.baku-dreameater.net/archives/9331) where i took this test from.

If your pepper IP is "192.168.1.131" and you are connected to pepper this should work.
```
roslaunch test_stream_audio.launch
```
Or run the script with python
```
python scripts/test-scripts/pepper_sound.py 
```
If you have a different pepper IP or port, do this.
```
python scripts/test-scripts/pepper_sound.py  --ip xxx.xxx.xx.xx --port xxxx
```
OR Change this
```
# In pepper_sound.py change the default to your pepper IP and port.
parser.add_argument("--ip", type=str, default="192.168.1.131", help="PEPPERS IP ADRESS, just ask pepper")
```