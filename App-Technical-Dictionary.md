##The following information describes the purposes of key classes, methods, and variables in the _ChristmasBirdCountApp_ mobile app project.##
###Main Screen of the App:###
* **MainActivity.cs** -> The main class of the mobile Android app.  This class contains the code for buttons and functions accessible from the main app screen (the user's sightings list).
* **Main.axml** -> Defines the GUI (buttons, text, and layout) associated with MainActivity.cs.
private List<BirdCount> masterBirdList; -> Most up-to-date list of all birds in North America, provided by the ABA; Used by search function to add birds to "workingBirdList."
* **private List<BirdCount> workingBirdList;** -> List of all birds with counts > 0; This list is submitted with email report to Compiler.
* **private List<BirdCount> filteredBirdList;** -> List used so that filtering can be performed on "masterBirdList" without actually modifying "masterBirdList."
* **public static Stream FilePath { get; private set; }** -> Variable to hold the path at which the CSV file is saved on the device.
* **public static int totalSpeciesSeen;** -> The total number of various bird species seen (number of birds added to "workingBirdList").
* **public static int totalBirdsSeen;** -> The total number of all birds seen (across all species in "workingBirdList").

###Pop-Ups (Fragments):###
* **AddBirdPopUp.cs** ->
* **AddBirdPopUp.axml** ->
* **ClearAllPopUp.cs** ->
* **ClearAllPopUp.axml** ->
* **PopUp.cs** ->
* **Pop.axml** ->
* **PopUpAdd.cs** ->
* **BulkAdd.axml** ->

###Submit Email Screen:###
* **EmailFormActivity.cs** ->
* **EmailForm.axml** ->
* **Email.cs** ->
* **SmtpConnection.cs** ->
* **Decryptor.cs** ->
* **EmailResource.resx** ->

###Other Classes and Layouts:###
* **BirdCount.cs** ->
* **BirdListFile.cs** ->
* **row_adapter.cs** ->
* **Search.cs** ->