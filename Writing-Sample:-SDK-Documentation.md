This document details the functions and commands required to use the Plattar SDK vX.YY.X onwards.

## Base Engine Setup
The base Plattar engine can be set up using the following code block:


     import PlattarSDK

     // check if Augmented Reality is supported.
     if (PlattarCVSession.isARSupported()) {
     // initialise the base instance of the Engine. The PlattarEngine interface
     // is thread safe and can be called from different threads.
     let app:PlattarEngine = PlattarCVSession.initPlattarView() as! PlattarEngine
     
     // grab our app code from info.plist file. The app code is a String which can
     // be generated via the Plattar API. See the "How to Generate App Key" Guide for more info
     let appCode:String = Bundle.main.object(forInfoDictionaryKey: "APP_CODE") as! String

     // Before we do anything, we must setup our engine. This is a fairly expensive process
     // which internally initialises the base UI/Template/AR Systems. Avoid using this function
     // multiple times if battery consumption is an issue. The setup() function can be run
     // pre-emptively to pre-setup all required systems, allowing for a faster startup.
     app.setup(PlattarSettings(keyString: appCode))

     // This will start the Plattar Engine in an asynchronous manner. It will take a few seconds depending
     // on device speed and internet connection. Due to the nature of Augmented Reality, this function will
     // utilize and use up the battery quickly. If Augmented Reality is not required, the engine should be
     // paused to save battery power.
     app.start()

     // once AR starts, it is the devs responsibility to put everything for display. The Plattar Engine
     // provides a single UIView which should be grabbed and put on display manually. For optimal results
     // the App View should be the same size as the Device Screen. Use the resize() functionality if
     // different sizes are required.
     let appView:UIView = app.getParentView()`
`}`