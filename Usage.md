1. Through roslaunch
```
roslaunch pepperspeech pepperspeech.launch
```

2. Through python command line
```
python stream_audio.py --ip YOUR PEPPER IP ADRESS --port YOUR PEPPER PORT
```

3. Through another python script in ROS  
```
    import roslib
    import rospy
    import actionlib
    import rospkg
    import imp
    import sys
    import time
    import qi
    
    rospack = rospkg.RosPack() 
    package_path = rospack.get_path('pepperspeech') + '/scripts/stream_audio.py' # Quite crude, os.path might be good to use here.
    speech = imp.load_source('StreamAudio', package_path)
    
    pepper_ip = "192.168.1.131" # Your pepper IP adress
    pepper_port = 9559 # Your pepper Port
    
    # Using session instead of application as it can be initialized more then once. 
    
    try:
      connection_url = "tcp://{0}:{1}".format("pepper_ip, pepper_port)
      app = qi.Session()
      app.connect(connection_url)
    except RuntimeError:
      print "Can't connect to Naoqi at ip \" {0} \" on port {1}. \nPlease check your script arguments.".format(pepper_ip, pepper_port)
      sys.exit(1)
    
    player = speech.StreamAudio(app)
    app.registerService("MyStreamAudio", player)
    player.start("MyStreamAudio")