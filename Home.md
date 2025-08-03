Welcome to the FrameRx-Matchmaker wiki!
Start of Requirements Details:

High Level Project Details: This project would be for a mobile phone application that would be used by health volunteers (users) in third world countries to match a client's prescription with the eye glass frames available from an internal database of frames currently available at the site.  A single user would share their wifi, and multiple phone users would be able to communicate with each other without internet access, to search for frames, and mark frames as removed, keeping all phone's data up-to-date.  Users will be responsible for downloading and installing the app ahead of time.  Frames will be stored in numbered bags, and assigned a frame number which will be a unique number within the bag.

Requirements:
- The app should work on both Android and Apple phones.
- The app should provide for a way to import and export the eye glass frames database in excel format.  The data should include the frames, and the prescription of each lens, as well as if it is a men's, woman's, or children's frame, and what the frame's bag number and frame number are.
- When workers arrive at the start of the day, one person will turn on wifi sharing on their phone, open the app, and declare that their device is the server.  All users will connect their phones to the single server user's wifi, and connect their app to the server app.  This will enable them to then search for frames, and mark frames as removed.
- Each device will maintain a local version of the data, and display the last time (down to the second) data was sync'd with the server.
- If the single server phone or app dies, users will get together, and determine the phone that shows the most recently sync'd data.  The user of that phone will then turn on their wifi, and declare in the app, that they are the server.  All other devices will then need to connect to the new wifi device and server.  All data will need to be sync'd to the new server.
- Users should be able to search the data locally on their device.  This is done by entering in the entire client's prescription into the app, including the Sphere, Cylinder, and Axis, and the client's additive power needed for reading/bifocals.  The app will then attempt to rank all frames by the best possible frame based on the client's prescription, and display the frame's bag number and frame number, the perceived match percentage of the frame from 0-100% for the whole frame, as well as for the left lens and right lens separately, and if the frame's type (Men's, Woman's or Children's).  Users may then filter the results by frame type, and sort by individual, or lens specific match percentage.
- Users can mark a frame as "bestowed" when the client accepts the frame and takes it home, or "Missing".  "Bestowed" and "Missing" frames will not be included in the search results, but will be in the local database, and sync'd to the server for exporting.
- Users can mark an entire bag as "Missing", which will mark all frames within the bag as "Missing".
- The user interface for entering the prescription will be streamlined, providing separate buttons for entering whole numbers 0-15, as well as separate buttons for decimals, .00, .25, .50, and .75.

Example Interface for entering in the client's prescription.
<img width="470" height="587" alt="image" src="https://github.com/user-attachments/assets/a4980608-7de3-41ef-b870-3193b25e2498" />
