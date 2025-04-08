# Meeting 1: January 18, 2025
Focus: Project kickoff & role assignment

    •    Kailie: Helped brainstorm app concept and camera feature ideas

    •    Krutika: Researched Firebase setup and structure

    •    Jacob: Suggested daily prompt idea and initial app flow. Created Figma UI mock. 

Struggles:

    •    Choosing a realistic app idea for timeline

Next Steps:

    •    Set up GitHub repo and Firebase project

# Meeting 2: January 21, 2025

Focus: Initial code setup

    •    Kailie: Cloning of repo and installation of dependencies. Configuration of simulator with project. Beginning configuration of settings screen.

    •    Krutika: Cloning of repo and installation of dependencies. Configuration of simulator with project. Initial setup of firebase and user authentication. 

    •    Jacob: Created repo, set up tab navigator and initial UI. 

Struggles:

    •    Initial installation of project dependencies. 

Next Steps:

    •    Configure project base including persistent storage and improve navigation flow. Continue settings screen set up, UI, and user authentication. 

# Meeting 3: February 4, 2025

Focus: Notification functionality, user authentication, and further UI changes

    •    Kailie: Creation of placeholder UI components for gallery and feed.

    •    Krutika: Further configuration of user authentication services. 

    •    Jacob: Created README and cleaned up settings file. 

Struggles:

    •   Configuring the user authentication to work in the simulator, switching expo to development build. 

Next Steps:

    •    Merge user authentication services and improve notification functionality.


# Meeting 4: February 11, 2025

Focus: User authentication improvements and installation of user authentication dependencies among team members. 

    •    Kailie: Adjustments to welcome screen and login UI. Inclusion of daily prompt into UI across tabs. 

    •    Krutika: Addition of welcome screen and configuration of welcome + signup screen into navigation. 

    •    Jacob: Improved notification functionality. Resolved bugs with new navigation configuration. Began initial camera setup. 

Struggles:

    •     User authentication installation among other team members.  

Next Steps:

    •    Ensure all team members can switch to development build in simulator and configure project to run successfully. 

# Meeting 5: February 13, 2025

Focus: Catch up team members on project progress and dependency installation

    •    Kailie: Updated home and feed UI to connect better with prompt UI. 

    •    Krutika: Assisted users with user authentication installation and developer-side bugs. 

    •    Jacob: Assisted team members with camera dependency installation and usage. 

Struggles:

    •    Ensuring all team members can run project and all functions work on simulator. 

Next Steps:

    •    Improve Android emulator functionality and continue camera development. 

# Meeting 6: February 18, 2025

Focus: Add username field and finish camera configuration 

    •    Kailie: Style of camera buttons and photo preview. 

    •    Krutika: Added username field and connected this additional user credential to firebase. 

    •    Jacob: Switch from react-native-camera to expo-camera, continue camera functions.

Struggles:

    •    UI overlap with camera and nav bar, photo not previewing properly on iOS simulator and after capturing. 

Next Steps:

    •    Improve UI and configure photo for cloud storage upload. 

# Meeting 7: February 25, 2025

Focus: Camera functions, bug resolution, and more user authentication features. 

    •    Kailie: Improved camera UI and settings UI. Resolved minor bugs in the app. 

    •    Krutika: Setup of logout and edibility of username in settings. 

    •    Jacob: Finish camera functions and successful configuration of camera on Android emulator. 

    •    Israel: Resolved settings time picker bug on Android. 

Struggles:

    •    Expo's background notification behavior was inconsistent after further testing the app. 

Next Steps:

    •    Improve welcome/signup UI and continue additional authentication-related functions like logout and username adjustments. 

# Meeting 8: March 4, 2025

Focus: Settings enhancements and cleanup

    •    Kailie: Improvements to feed UI, sign in UI, camera UI, and daily prompt UI. 

    •    Krutika: Finalization of username edibility and logout functionalities. Addition of stay-logged-in feature. Configuration of cloud storage and photo upload capabilities. 

    •    Jacob: Configuration for camera to open from notifications, adjustment of navigation to respond to notification event subscriptions. 

Struggles:

    •    Race condition between auth and Firestore on load

Next Steps:

    •    Rework username loading logic using onAuthStateChanged

# Week of March 9 – Spring Break (no meeting)

# Meeting 9: March 25, 2025

Focus: Refactor firebase code from react-native-firebase to expo-firebase

    •    Krutika: Refactored all user authentication functions to work properly with expo go. 

    •    Jacob: Initial learning of expo-firebase and mock set up of expo-firebase with expo go. Configuration of app to work with expo go. 

Struggles:

    •    Updating team on how to run project post refactor and installing dependencies. Configuring app to connect to database using expo-firebase. 

Next Steps:

    •    Test app on real device using newly configured expo go. 

# Meeting 10: April 1, 2025

    •    Kailie: Investigated and helped test the persistent guest username issue. Helped validate UI behavior during login/logout. Fixed notification bug.

    •    Krutika: Fixed user authentication persistence bug.

    •    Jacob: Configured project for testing with Jest. Added tests related to persistent storage and notifications. Refactored prompt UI.

Struggles:

Setting up Jest, mocking AsyncStorage and expo-notifications for testing.

Inconsistent loading of username during auth transitions

Next Steps:

    •    Expand testing coverage to camera, feed, and settings screens. Finalize UI spacing and responsive layout polish. Preparing 
         screenshots and content for documentation/wiki.

# Meeting 11: April 8, 2025

Focus: Final testing of gallery functionality and ensuring smooth app flow for submission

    •    Kailie:

         The issue where the toggle for enabling/disabling notifications wasn't working has been resolved.

         Cleaned up the time picker UI.

         Applied styling adjustments for better alignment and spacing, ensuring a consistent and clean look across the Settings screen.

         Krutika:

         Added date formatting for when each image was uploaded, and displayed on picture.

         Implemented functionality to display the username of the user who uploaded each image.

         Fetched username from Firebase Firestore and displayed is above each image in the feed.

         Added username styling and displayed in a separate box for a clean and pleasant look.

         Fixed update username alert bug.

         Jacob:

         Fixed persistent login bug.

Struggles:

    •    Bugs that we fixed. The username, authentication, toggling notifications.

Next Steps:

    •    FINALIZE AND SUBMIT