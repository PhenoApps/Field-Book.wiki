## Install

### Option 1: Android Studio

* Install Android Studio: [https://developer.android.com/studio/install](https://developer.android.com/studio/install) 
* Start Android Studio, then use the toolbar to select `File` -> `New` -> `Project from Version Control`
* Enter `https://github.com/PhenoApps/Field-Book.git`
* Android Studio will clone Field-Book into its `AndroidStudioProjects` directory, and then prompt to open it in the existing window or in a new window.
* Once opened, Field-Book can be explored using the navigation bar, edited in the editor window, and built via the build menu in the toolbar. 

### Option 2: Command Line

Install prerequisites:
* git (in order to clone the repository) 
* Java Development Kit (JDK) (in order to compile the java source code)

Clone the Field-Book repository:
```bash
git clone https://github.com/PhenoApps/Field-Book.git
```
Explore and edit the project using your preferred editor. Build the project using:
```bash
./gradlew build
```

## Architecture

### App

### Documentation

The reStructuredText (.rst) files and images in this directory on the `docs` branch are used to assemble the user documentation. Anytime they are updated, a new Read the Docs build is generated and published to [docs.fieldbook.phenoapps.org](https://docs.fieldbook.phenoapps.org/)

### Database

![Field-BookSchema](https://github.com/PhenoApps/Field-Book/assets/11297346/4b2e5172-8013-4fd6-83e7-bd68817025fe)
[Interactive schema on dbdiagram.io](https://dbdiagram.io/d/64777da8722eb7749428f322)

