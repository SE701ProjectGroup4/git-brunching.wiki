# WIP
For single page and multi-page menus:
![Menu pop up diagram](https://user-images.githubusercontent.com/40927123/79405836-8a24da80-7fe9-11ea-9e36-30b44363103b.png)

## Functionality
- Clicking Cancel closes pop up
- Clicking outside of the main panel also closes pop up
- Clicking Make Booking take use to time selection and # of guests screen
- If restaurant has multi-page menus then buttons with the left and right chevrons allow users to cycle through them
  - The currently displayed page is also highlighted by one of the pagination dots at the bottom.

## Styling
Most of these use pre-existing themes/classes like in this file: [LandingPage.module.css](https://github.com/SE701ProjectGroup4/git-brunching/blob/master/frontend/src/landing/LandingPage.module.css)
- Main Panel
  - background: white
  - box shadow: -1px 7px 35px -14px rgba(0,0,0,0.75)
  - size: as shown above is 655x864px but will probably change
- Name
  - font: Roboto bold 24px
  - color: black
- Horizontal line
  - color: #C8C8C8
  - thickness: 1px
- Menu Image
  - size: as shown above is 581x731 but will probably change


- Arrows
  - text: ' **‹** ' ' **›** '
  - font: Roboto bold 72px
  - color: white 50% opacity
- Pagination Dots
  - size: 10px
  - fill: white 50% opacity (100% on active dot)


- Buttons - Existing implementation here: [BookingEditPopupButton.js](https://github.com/SE701ProjectGroup4/git-brunching/tree/master/frontend/src/landing/edit)
  - border-radius: 4px
  - height: 36.5px
  - width: 138px (or more if required)
  - font: Roboto 14px CAPS
  - text-alignment: vertically and horizontally centered
  - spacing: 20px
- Cancel Button 
  - fill: white (on hover #45C766)
  - border: 1px #45C766
  - text color: #45C766 (on hover white)
- Make Booking Button
  - fill: #45C766 (on hover #459651)
  - border: 1px #459651
  - text color: white