# **UI UX Flow Map**
<img width="1416" height="1201" alt="Screenshot 2025-11-05 154323" src="https://github.com/user-attachments/assets/2049cb95-bd65-4941-8592-f7dc94c9c770" />
Figma Prototype, limited access: [here](https://www.figma.com/design/jJBFHXkL2vsA7sonQj4sUp/TripView?node-id=0-1&t=SodGfVH2IUAmituf-1)

# **UI/UX Design**
All vector images for icons and buttons are from the [material 3 design kit](https://m3.material.io/)
This is except the Camera Icon which is from [Flaticon's free UI Icons](https://www.flaticon.com/free-icon/camera_2956744)

The generic profile picture is from Figma's [material 3 design kit](https://www.figma.com/community/file/1035203688168086460)

These resources were licensed under the [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/)

***
<img width="375" height="111" alt="Screenshot 2025-11-05 174744" src="https://github.com/user-attachments/assets/59c795ac-fb69-4564-b1f6-456de977f465" />

# **Navigation bar**
[Navigation bar file](https://github.com/MetisArom/the-clankers/blob/main/TripView/app/src/main/java/theclankers/tripview/ui/navigation/BottomNavBar.kt#L24C1-L80C1) 


[Navigation definitions](https://github.com/MetisArom/the-clankers/blob/309b57dc435de844e91166918eeedaac870f6f44/TripView/app/src/main/java/theclankers/tripview/ui/navigation/NavDefinitions.kt#L25C1-L209C10)


[Navigation Operations](https://github.com/MetisArom/the-clankers/blob/309b57dc435de844e91166918eeedaac870f6f44/TripView/app/src/main/java/theclankers/tripview/ui/navigation/NavDefinitions.kt#L247C1-L297C2)


The navigation bar displays a home icon which takes the user to the home page, a camera icon which takes the user to the camera screen, a magnifying glass icon which takes the user to the friends screen, and a person icon which takes the user to the profile screen. The icon corresponding to the selected screen is highlighted. During usability testing, all of the tested users used the navigation bar to get to and from different screens, there were no changes made. 


***

<img width="813" height="1177" alt="Screenshot 2025-11-05 183619" src="https://github.com/user-attachments/assets/fa806ab4-518a-40ea-8a41-3afe290e206b" />
<img width="820" height="1016" alt="image" src="https://github.com/user-attachments/assets/a555fab8-f4b0-41c6-97a0-37f5f37f5ab6" />

# **Home Page/ Trip Screen**
[Trips/Home Screen](https://github.com/MetisArom/the-clankers/blob/main/TripView/app/src/main/java/theclankers/tripview/ui/screens/Trips.kt#L22C1-L70C1)


[Create trip button](https://github.com/MetisArom/the-clankers/blob/309b57dc435de844e91166918eeedaac870f6f44/TripView/app/src/main/java/theclankers/tripview/ui/components/CreateTripButton.kt#L28C1-L61C2)


[List component](https://github.com/MetisArom/the-clankers/blob/main/TripView/app/src/main/java/theclankers/tripview/ui/components/ListComponent.kt#L5C1-L18C1)


[Header text](https://github.com/MetisArom/the-clankers/blob/main/TripView/app/src/main/java/theclankers/tripview/ui/components/HeaderText.kt#L15C1-L25C1)


We decided to rework the trip creation button to be included at top of trip list as a ghost button because 0% of test users were able to successfully create a trip. Each of the users trips are displayed below the create trip button so that users can easily see the trips that they have already created. Test users were able to use this page to find the trip they had created. Beneath the list of the users' trips the user can scroll down and see a list of their friend's trips and their own archived trips. 

***
<img width="820" height="1513" alt="Screenshot 2025-11-05 184701" src="https://github.com/user-attachments/assets/52035453-8688-4265-a29c-aefdd0098899" 
/>
<img width="651" height="1395" alt="image" src="https://github.com/user-attachments/assets/8ec0e962-cbf7-4252-ac76-88dacc6eeddb" />

<img width="382" height="875" alt="unnamed (1)" src="https://github.com/user-attachments/assets/129fe900-7393-4277-8bc4-54e956c319fd" />



# **Create Trip**
[Trip Creation Form](https://github.com/MetisArom/the-clankers/blob/c26b258534b20f29c16acde2a1d6bccf4c4c2594/TripView/app/src/main/java/theclankers/tripview/ui/screens/TripCreationForm.kt#L4)


[Select Itinerary Page](https://github.com/MetisArom/the-clankers/blob/c26b258534b20f29c16acde2a1d6bccf4c4c2594/TripView/app/src/main/java/theclankers/tripview/ui/screens/TripFormPt2.kt#L4)


[Create trip page button](https://github.com/MetisArom/the-clankers/blob/bdf2fee334b64d7d3d9b4a9e61d72f97a46fd78e/TripView/app/src/main/java/theclankers/tripview/ui/components/CreateTripButton.kt)


[Toast Popup](https://github.com/MetisArom/the-clankers/blob/fc226c8eb2a47bf9a243d64840697cddb6774f61/TripView/app/src/main/java/theclankers/tripview/ui/screens/TripFormPt2.kt#L40C3-L49C6)


The create trip workflow starts with a form that allows users to input text. Their input is sent to the LLM which uses it to create an itinerary for them. Once the LLM responds, the user is presented with a list of trip options. After selecting a preferred trip, a confirmation popup appears, indicating that the trip has been successfully created. During our usability testing, 88% were confused about whether or not they had successfully created a trip, so we added a confirmation pop up that appears when the user successfully creates a trip. Furthermore, we changed the button text to read "create trip" for the same reason. Originally, we had a dropdown feature that allowed users to preview the stops for a given proposed trips. However this confused 48% of test users so we removed this feature and only included the description. 

***
<img width="1080" height="2280" alt="image" src="https://github.com/user-attachments/assets/620a6063-07d7-4e98-87a3-fe0fefccdeaa" />


# **View Trip**


[View trip page](https://github.com/MetisArom/the-clankers/blob/main/TripView/app/src/main/java/theclankers/tripview/ui/screens/ItineraryScreen.kt#L35C1-L106C1) 


The screen below shows how when a user selects a specific trip, the top bar has a navigation, Edit, and chat button. Beneath this, there is a list of stops on the selected trip. Next to each stop is a checkbox that says "completed." Originally, there was no text next to the checkbox which confused 62% of users who were not able to mark a stop as complete. There is an archive trip button at the bottom. We decided to rename this button to "archived trip" from "mark trip as completed" as it confused 25% users who thought it was a save button. 

<img width="291" height="623" alt="image" src="https://github.com/user-attachments/assets/eb1e81cc-c837-47e8-87ed-b79fdc5065ae" />

**Edit Trip: **
The screens below demonstrates what happens when the user hits the Edit button. When the Edit button is clicked, users can remove stops by clicking icon (indicated with minus enclosed in circle) reorder stops by dragging (indicated by symbol with two lines). The screen on the right demonstrates the edit screens with a stop deleted. This screen also has an Add Stop button and a Manage Friends button, which will lead them to the appropriate screens. Once users are satisfied with the stops and friends on their trip, they can hit the Save button. 

<img width="466" height="481" alt="image" src="https://github.com/user-attachments/assets/a0a5f7b0-19f5-4fe9-824f-8d2fbc40b098" />

**Add Stop:** 
The screen is what the user would see when the Add Stop button is clicked. 

<img width="246" height="492" alt="image" src="https://github.com/user-attachments/assets/d752a3e7-d940-429b-ba58-d77b40c1cbd0" />

**Manage Friends**
This screen shows what the user sees after selecting Manage Friends. The trip owner can add or remove participants from the trip. The top section displays users who are already part of the trip, and tapping the ‘X’ icon removes them. In the bottom section, the trip owner can search for additional users by username and add them to the trip by selecting the checkmark icon.
 
<img width="243" height="481" alt="image" src="https://github.com/user-attachments/assets/1ab6a8a4-0d09-4ac8-a218-fb7857b0b333" />



***

# **View Stop**


<img width="315" height="702" alt="image" src="https://github.com/user-attachments/assets/cc713b10-f706-45f7-b1f9-d2dff831bcc6" />


[View stop page](https://github.com/MetisArom/the-clankers/blob/c26b258534b20f29c16acde2a1d6bccf4c4c2594/TripView/app/src/main/java/theclankers/tripview/ui/screens/StopScreen.kt)


When a user selects a specific stop, they are taken to a screen that shows more information about that stop such as ratings, price range, hours, and address. There are two buttons: "See in Google Maps", which takes the user to the Google Maps entry for that stop and "Get Directions", which sends the user to the Google Maps direction page with the stop location preset. Many of our test users successfully found and understood the "Get Directions" button, so we did not make changes to it.
***

<img width="650" height="1210" alt="Screenshot 2025-11-06 024456" src="https://github.com/user-attachments/assets/bae48d2c-1011-49f8-835a-c71db9886ef1" />

# **Edit Trip**
[edit trip page](https://github.com/MetisArom/the-clankers/blob/c26b258534b20f29c16acde2a1d6bccf4c4c2594/TripView/app/src/main/java/theclankers/tripview/ui/screens/EditItinerary.kt)

The edit trip page has an add stop button across the top. Below, there is a list of stops with a delete button and microcopy bars on each list item. We added microcopy bars to imply drag and drop functionality as only 62% of our test users were able to find it. 

***
<img width="687" height="1351" alt="Screenshot 2025-11-05 231903" src="https://github.com/user-attachments/assets/d71e7e7e-ca5d-4d9f-83bd-c04eaa87494c" />

# **Navigation**
[Navigation page](https://github.com/MetisArom/the-clankers/blob/main/TripView/app/src/main/java/theclankers/tripview/ui/screens/NavigationScreen.kt#L38C1-L142C1)


The edit trip screen shows a map with each of the stops for the given trip marked as waypoints on the amp. At the bottom of the screen are two buttons, one that shows the direct route and one that shows the driving route. 62% of users did not know they could click on the stops on the map so we added text to make it clearer. Secondly, 62% of test users also were unable to find the direct route between stops so we re-worded the button to say "Show Direct Route."

***

<img width="1080" height="2280" alt="image" src="https://github.com/user-attachments/assets/23b0d724-0334-4c5e-8bb0-4354a0414e18" />


# **Chat Window** 
[Chat Screen](https://github.com/MetisArom/the-clankers/blob/main/TripView/app/src/main/java/theclankers/tripview/ui/screens/LLMChat.kt#L115C1-L218C1)

The chat feature allows users to learn more about their trip by chatting with an LLM. It features a back button on the top, a stream of messages in the middle of the screen, and a text box on the bottom. During usability testing, there were no issues with the chat workflow so no changes were made.

***
<img width="751" height="1235" alt="Screenshot 2025-11-05 184822" src="https://github.com/user-attachments/assets/3475b7f1-656e-4bc3-b72c-7f1fcf3d80e3" />
<img width="782" height="1474" alt="Screenshot 2025-11-05 184859" src="https://github.com/user-attachments/assets/29af0850-5bcf-4436-815d-c2d2be1f46ae" />
<img width="1080" height="2280" alt="image" src="https://github.com/user-attachments/assets/8f40b3d9-5588-4aca-8e48-2b69b6365648" />

# **Camera**
[Camera Page](https://github.com/MetisArom/the-clankers/blob/main/TripView/app/src/main/java/theclankers/tripview/ui/screens/CameraScreen.kt#L131C1-L164C1)

[Camera Button](https://github.com/MetisArom/the-clankers/blob/main/TripView/app/src/main/java/theclankers/tripview/ui/screens/CameraScreen.kt#L172C1-L227C1)


[Camera Confirm Screen](https://github.com/MetisArom/the-clankers/blob/main/TripView/app/src/main/java/theclankers/tripview/ui/screens/CameraConfirmScreen.kt#L54C1-L106C1)


[Landmark Context Screen](https://github.com/MetisArom/the-clankers/blob/main/TripView/app/src/main/java/theclankers/tripview/ui/screens/LandmarkContextScreen.kt#L45C1-L106C1)

The header says "Camera" and has instructions to take a picture of a landmark to get more context on it. Below that is a preview of an image from the android camera. Beneath that is a custom capture button using an icon from Flaticon. When the user takes a picture, they are presented with a screen that shows the picture they just took and prompts them to either take a new picture (which takes them back to the original camera screen) or get context from the LLM. When the user gets context from the LLM it brings the user to another screen that has the "take new image" button at the top, displays the iamage they just took (but scaled down) and the text output from the LLM below it. There was an 100% success rate with the camera workflow so there were no changes made.

***

<img width="585" height="1207" alt="image" src="https://github.com/user-attachments/assets/d998913b-0aaf-4dc7-94de-e6ecd3b0f9a6" />

<img width="599" height="1319" alt="Screenshot 2025-11-05 232114" src="https://github.com/user-attachments/assets/6c94c9f9-286d-4963-a23f-8fe5052d1e47" />

# **Search Friends**
[Search friends page](https://github.com/MetisArom/the-clankers/blob/main/TripView/app/src/main/java/theclankers/tripview/ui/screens/FriendsScreen.kt#L39C1-L88C1)


[Search bar component](https://github.com/MetisArom/the-clankers/blob/main/TripView/app/src/main/java/theclankers/tripview/ui/components/SearchBar.kt#L25C1-L81C1)


The friends screen shows a list of friends at the top of the screen and a list of invite requests below. At the top of the screen is a search friends button that allows users to search for new friends by name. All of the test users were able to find the friends screen and search for new friends with no issue, so we didn't make any changes. 


***

<img width="448" height="832" alt="Screenshot 2025-11-05 190321" src="https://github.com/user-attachments/assets/b29e927c-cce9-456c-abee-92efa6443768" />

# **User Profile**
[Profile page](https://github.com/MetisArom/the-clankers/blob/main/TripView/app/src/main/java/theclankers/tripview/ui/screens/ProfileScreen.kt#L21C1-L40C1)


[Profile component](https://github.com/MetisArom/the-clankers/blob/main/TripView/app/src/main/java/theclankers/tripview/ui/components/ProfileComponent.kt#L24C1-L36C1)


[List component](https://github.com/MetisArom/the-clankers/blob/main/TripView/app/src/main/java/theclankers/tripview/ui/components/ListComponent.kt#L5C1-L17C1)


At the top, there is a profile picture (generic, from the Figma material 3 design library) next to the logged in user's first name, last name, and username. Below this information is an edit profile button. Below the profile information, there is a list of the user's trips. During testing, every user was able to edit their profile and use the trip list to get to a specific list. Thus, we didn't make any changes. 

***
<img width="612" height="1124" alt="Screenshot 2025-11-06 003103" src="https://github.com/user-attachments/assets/2599533b-1728-4bcd-af9f-adf81c34c1dd" />


# **Edit user profile**
[Edit user profile ](https://github.com/MetisArom/the-clankers/blob/main/TripView/app/src/main/java/theclankers/tripview/ui/screens/EditProfileScreen.kt#L24C1-L250C1)


The edit user profile page has text inputs for changing the first name, last name, username, likes and dislikes. If the user scrolls down and a save changes at the bottom. Our test users were able to find this page and change their information. However, we added the likes and dislikes section so that the user could specify their likes/dislikes themselves instead of the LLM inferring for them. From user feedback, in which most users indicated that they wanted the LLM to take their preferences into account, we decided to add text input so the users trust the LLM's suggestions.