# Intro

When developing on the Mac, I've used **Instruments** to analyze how much CPU and Memory is being utilized by the app. It is available via XCode, but can be used standalone -

# Startup

![](https://raw.githubusercontent.com/diatrophy/pxComponents/master/docs/images/analysis/analysis_open_instruments.png)

# Adding Metrics

Upon opening Instruments you can add 2 metrics to monitor on the top right corner -

## CPU

![](https://raw.githubusercontent.com/diatrophy/pxComponents/master/docs/images/analysis/analysis_select_allocations.png)

## Time Profiler

![](https://raw.githubusercontent.com/diatrophy/pxComponents/master/docs/images/analysis/analysis_select_time_profiler.png)

The metrics to monitor should now show up in pane below

![](https://raw.githubusercontent.com/diatrophy/pxComponents/master/docs/images/analysis/analysis_added_monitoring.png

# Select app to monitor

In the top right corner of the window click on the section next to `your home directory` to invoke a drop down

![](https://raw.githubusercontent.com/diatrophy/pxComponents/master/docs/images/analysis/analysis_select_application.png)

and scroll down until you see `pxscene`

![](https://raw.githubusercontent.com/diatrophy/pxComponents/master/docs/images/analysis/analysis_px_scene_select.png)

# Monitoring

Next click on the record button to begin monitoring of the app

![](https://raw.githubusercontent.com/diatrophy/pxComponents/master/docs/images/analysis/analysis_record_button.png)

Your app will come into focus, while metrics are being collecting in the background. You can now perform actions within your app - if you wish to test how much CPU or memory is being utilized. As you switch back to `Instruments` you should see a graph indicating how much memory and cpu is used -

![](https://raw.githubusercontent.com/diatrophy/pxComponents/master/docs/images/analysis/analysis_cpu_memory_graph.png)

