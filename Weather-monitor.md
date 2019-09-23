The WeatherMonitor is a very simple RIAPS application with one publisher and one subscriber node. The project can be downloaded from [here](https://github.com/RIAPS/riaps-apps/tree/master/apps-vu/WeatherMonitor/Cpp). First, let's see the model file:

```sh
app WeatherMonitor {
    message TempData;

    component TempSensor in C++ {
      timer clock 5000;
      pub ready : TempData;
    }

    component TempMonitor in C++ {
      sub tempupdate : TempData;
    }

    actor WeatherIndicator {
       {  
          sensor : TempSensor;
       }
    }

    actor WeatherReceiver {
       {  
          monitor : TempMonitor;
       }
    }
}
```

You can see, there are two components: `TempSensor`, `TempMonitor` and one message type: `TempData`. Before we dig into the C++ implementation it worths to check the project structure:

![Object](fig_wm_folders.png)



