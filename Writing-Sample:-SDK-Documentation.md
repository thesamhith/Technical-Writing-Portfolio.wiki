This document details the functions and commands required to use the Plattar SDK vX.YY.X onwards.

## Base Engine Setup
The base Plattar engine can be set up using the following code block provisioned by Plattar:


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
     let appView:UIView = app.getParentView()

## Engine Documentation

#### Setup Function: 
`app.setup(settings)`
Call the setup function before any other function. This initializes the primary internal interfaces, allocates internal memory, and starts threaded jobs to pre-download and set up data for the app. Remember to call this function only once.

#### Register Function: 
`app.register(forEventCallback:WebEvent, withCallback:{(dict:[AnyHashable : Any]?)  -> Void`
Because the Plattar Engine operates asynchronously, it’s beneficial to listen for events as they happen. For a comprehensive list of events, refer to the WebEvent enum in PlattarWebEvent.h within the PlattarSDK.framework

#### Content View Function: 
`app.getContentView() as! UIView`
Sometimes, you need direct access to the internal views. This function returns the managed view used for rendering both the 2D UI (as defined in the CMS) and the 3D Augmented Reality scene. Internally, this view utilizes WebGL for rendering commands.

#### Camera View Function: 
`app.getCameraView() as! UIView`
In certain situations, you may need direct access to the internal views. This function returns the managed view used for rendering the Camera/World view. It’s essential for immersing the user in the 3D Augmented Reality world. Internally, this view utilizes Metal, and camera data is delivered via ARKit.

#### Parent View Function: 
`app.getParentView() as! UIView`
Use the view returned by this function as a parent view that encapsulates the internal Content/Camera views. You can then add this view to your own view hierarchy.

#### Resize Function: 
`app.resize(newSize)`
Use the view returned by this function to resize the UIView instance obtained from app.getParentView(). You can adjust the view size to a custom value. For optimal performance, consider setting the view size to match the device screen dimensions.

#### Screen Size Function: 
`app.resizeToScreenSize()`
Use the view returned by this function to resize the UIView instance obtained from app.getParentView(). You can adjust the view size to match the current screen dimensions. This is also the default behavior.

#### Start Function: 
`app.start()`
Initiates the Augmented Reality engine and loads the 2D UI defined in the Plattar CMS. The duration of this process depends on device speed and internet connection. Once the engine starts, battery consumption will increase until it’s stopped or paused.

#### Pause Function: 
`app.pause()`
When you pause the Augmented Reality module, the 2D UI remains functional. However, this action locks down the system. The template engine won’t be able to automatically resume the engine. Additionally, the template engine can also pause or resume the AR module if AR isn’t in use.

#### Resume Function: 
`app.resume()`
Resumes the previously paused Augmented Reality module. The Augmented Reality engine can now be automatically paused by the template engine if it’s not being used (for example, when the user is only navigating the 2D UI and the background camera is not visible)

#### Hide Function: 
`app.hide()`
Use the hide views function to internally pause the Augmented Reality engine and remove the 2D UI/Camera Views from the parent view hierarchy. This is useful when Augmented Reality is no longer in use, and you want to save battery. Note that some background processes may continue to run.

#### Show Function: 
`app.show()`
Use the show views function to display all previously hidden views.

#### Destroy Function: 
`app.destroy()`
Use the destroy function to reset the current Engine, deallocate all memory, and end all background processes. This is useful when Augmented Reality is no longer needed for the current app instance. To re-initialize the engine into a new state, run the setup() function again.