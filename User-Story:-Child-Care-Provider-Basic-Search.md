# Child Care Provider Basic Search 


## USER STORY
### As a caseworker or parent, I would like to perform a basic search for child care providers so that I can choose the best provider for a child.

## STATIC CONTENT
* Logo
* App Name (Logo): Department of Human Services
* Visual screen elements
* Screen Title: Search For Childcare Providers.
* Screen Subtitle: Select the parameters from drop-down and hit search.

## FORM FIELDS
* County
  * Field label: County
  * Field Type: Drop down.
  * Field Options: All U.S counties
  * Default Value: Yazoo

* City
  * Field label: Time of Service Preferred
  * Field Type: Drop down.
  * Field Options: All U.S cities
  * Default Value: Yazoo City

* Quality Star Rating
  * Field Label: Quality Star Rating.
  * Field Type: Drop down.
  * Field Options: 1-5
  * Default Value: 5

* Provider Type
  * Field label: Provider Type.
  * Field Type: Drop down.
  * Field Options: Group Home/Center/Non Relative In Home/Non Relative Out of Home/Slot Contractor
  * Default Value: Center

* Provider Name
  * Field label: Provider Name
  * Field Type: Text Field.
  * Textbox limit: none
  * Textbox validation: Must be a valid provider name
  * Error message: None

* Show results in
  * Field label: Show results in
  * Field Type: Radio Button.
  * Field Options: List View /Map View
  * Default Value: List View

BUTTONS & LINKS
* Reset-Button
  * Label: Reset
  * Action: Resets all the values set prior.
* Search-Button
  * Label: Search
  * Action: Fetches results based on the selected criteria.
* Advance Search-Link
  * Label: Advance Search
  * Action: On click allows the user to perform advance search.


## ACCEPTANCE CRITERIA
1. On entering search parameter and clicking on search button user navigates to List of provider page
2. User can refine the search by using different filter criteria Country, city, provider and quality star rating



