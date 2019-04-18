# Future Iterations

### 1: Sync live GPS data with the app
Priority: 2
Units: 15
Allow GPS system to live-update coordinates into the app rather than after-the-fact
* Steps - establish communication between app and user. Send lat and long into database to track location for duration of the event. Pull from database.

### 2: Create a "message board" for users on the same operation
Priority: 4
Units: 20
Allow users to communicate within the app if on the same operation.
* Steps - create a login and operation # for each user, store in database. Create message board itself using these credentials. Enable notifications for the user.

### 3: Bluetooth Connectivity
Priority: 2
Units (Story Points): 15
Create connection between tracking device and application device
* Steps - establish a tracking device with bluetooth capabilities. Enable the bluetooth device to constantly track GPS data. Connect the tracking device with the app and import the GPS data. Sync the data with mapkit.

# Final Submission

### 1: Generate useful test cases (complete)
Priority: 2
Units: 8
Create test cases in order to test the UI functionality of the app
* Steps - Research testing in Swift and within Xcode. Decide on specific UI elements to test.

### 2: Create ability to pull GPS data from user and use it to set locations (complete)
Priority: 3
Units: 10
Must communicate with the device itself and the app
* Steps - Have input field (or pin marker) for lat and long. Check if valid. Communicate with the map to find that lat and long. Display to user.

# Iteration 3

### 1: Medical Center Location Layer (complete)
Priority: 2
Units: 5
Create the ability for the user to select locations for the medical center
* Steps - Create new panel within model view controller. Communicate this panel with the map itself. Set locations for medical.

### 2: Dog Route Location Layer (complete)
Priority: 1
Units: 6
Ability for the user to see the route the dog took 
* Steps - Create new panel within model view controller. Communicate this panel with the map itself. Receive locations from GPS data where the dog traveled.

### 3: Water Location Later(complete)
Priority: 2
Units: 5
Create the ability for the user to select locations for the water station
* Steps - Create new panel within model view controller. Communicate this panel with the map itself. Set locations for water.

### 4: Food Center Location Layer (complete)
Priority: 2
Units: 5
Create the ability for the user to select locations for the food center
* Steps - Create new panel within model view controller. Communicate this panel with the map itself. Set locations for food.

### 5: Living Quarters Location Layer (complete)
Priority: 2
Units: 5
Create the ability for the user to select locations for where the living quarters are
* Steps - Create new panel within model view controller. Communicate this panel with the map itself. Set locations for living quarters.

### 6: Map Feature Implementation (complete)
Priority: 3
Units (Story Points): 8
Allow Map to display features from the COC page (icons, paths, etc.)
* Steps - Communicate from the panel with icons to the actual map itself. Manage logos for each type of icon/path. Display on specific lat/long.

### 7: GPS Module Startup Script (complete, but scratched idea)
Priority: 1
Units (Story Points): 6
Create the startup script in the raspberry pi to run the GPS module
 
# Iteration 2

### 1. GPS Module (complete)
Priority: 2
Units (Story Points): 4
Connect GPS Module to the operating system and ensure it's communicating correctly

### 2. Sync (complete)
Priority: 1
Units (Story Points): 5
Create initial 'Sync' storyboard page and populate with fake devices

### 3. Maps (complete)
Priority: 1
Units (Story Points): 5
Create initial 'Maps' storyboard page with Satellite and Hybrid views

### 4. COC (complete)
Priority: 1
Units (Story Points): 5
Create initial 'COC' storyboard page with options to add new COC with details

### 5. Vitals (complete, but scratched idea)
Priority: 1
Units (Story Points): 5
Create initial 'Vitals' storyboard page and populate with labels that will contain vitals information

# Iteration 1

### 1. Hardware (complete)
Priority: 1
Units (Story Points): 3
Obtain compatible Raspberry Pi and compatible GPS Tracker hardware

### 2. Install OS (complete)
Priority: 1
Units (Story Points): 6
Install operating system on Raspberry Pi to enable GPS tracking

### 3. Update Firmware (complete)
Priority: 2
Units (Story Points): 3
Update firmware on Raspberry Pi and GPS Module

### 4. Initial Code (complete)
Priority: 1
Units (Story Points): 4
Create initial app skeleton. Includes opening launch screen and app delegates