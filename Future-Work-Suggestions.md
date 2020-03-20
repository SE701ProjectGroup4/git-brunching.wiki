![](./images/future_work.png)
![future_work](https://user-images.githubusercontent.com/41189871/77064881-2c7e8c00-6a45-11ea-989a-2ff4e021198b.PNG)
## Web-Front Setup
### Project Structure
The first thing to look at when considering how to contribute to this project would be to look at the unresolved Issues currently available. Once issues have been either selected or instantiated, the project structure of frontend will need to be considered.  
Having an awareness of the frontend project structure is critical to continuing work on Git-Brunching's frontend. If you want to add a new feature, make a new directory within '/frontend/src'. For seeing how individual members of the front-end team should be adding to the project, refer to the [git workflow](https://github.com/SE701Group3/git-brunching/wiki/Git-Workflow)). 'App.js', 'index.js', 'serviceWorker.js', and 'setupTests.js' are all just in 'frontend/src'. However, going a bit further, the directories for the respective pages will come up. 'booking', 'general', 'store', 'restaurant', and 'landing'. Each contains the necessary files for those respective webpages/features. If you wanted to add to those pages, it would be advised to work within those directories. Adding content for the ordering system would necessitate new folders for that.

### Route
To set up the website itself, React Router was used. You can learn more about it [here](https://reacttraining.com/react-router/web/guides/quick-start). When it comes to contributions, the practice is that you add Route components to the Router. When it comes to contributing, the current host URL can be maintained. When future developers would like to add to the project, they can add new pages by adding a Route. The Router can be located in App.js, as well as the Routes that it redirects to. For further reading, refer to the Router API.  

### Redux
 We used [Actions](https://redux.js.org/basics/actions/), [Reducers](https://redux.js.org/basics/reducers/), and [Epics](https://redux-observable.js.org/docs/basics/Epics.html) from Redux. . Epics were used for the majority of the API calls, so that it would be easier to manage our states.  
 If the developer's intent is to store items in a State, it's advised that you would make a subdirectory within this store directory, which will include both Actions and a Reducer. An Epic can also be included, but that would typically be if directly concerning API calls. Not necessarily an epic, that's more if you wanna do API calls. Usually, the API calls have three different types of actions. Default, Success, Fail. All Reducers need to get added to the React Router.

Currently only one booking is ever stored in state at one time. So any booking actions refer to the booking that is currently the focus. I.e. the booking that is being created or edited.  

## Ordering System
When the idea for the product was first being developed, there was a great deal of discussion regarding implementing a menu and ordering system in addition to the booking system currently being put in place. Due to time constraints, the decision was made to discard this section of the idea, and focus solely on the reservation system themselves. Future developers on this project will find this to be the most substantial contribution they can make to the project.  
The thought process was that once the client had selected a restaurant, they would then be able to see the menu. The menu could be accessible through a button on the page, which would drop down to show it. The food that can be ordered on the menu could be presented as a series of Cards from Material-UI, with a picture of the culinary item. If clicked in, the Card would expand into a popup, conveying the item description, its price, the ingredients present with options to remove or add more ingredients, and a text field for additional notes.  
 Once the customer is satisfied, they can click on some sort of Add to Cart button. On the side of the screen, potentially the right-hand side, there could be a running log of the items the customer has ordered, with the option to remove items from the Cart with a cross button. This was conceptualised to resemble how Dominos' ordering system functions, including the cart. Once the order is completed, the customer can click on a Confirm button in the Cart area, which will take them a Confirmation screen to review their Order. If they click on a Submit button, likely in the bottom right of the screen, it can take them to a Thank You For Submitting screen, potentially giving them their order number as well as a message that they should pay on arrival, with the option to redirect back to the landing page of the restaurant. These were merely some of the ideas that were been considered, and future teams do not have to follow them. They exist as a guide for how they could progress on implementing this idea.

## Revenue
Hosting service and Deals. 

## Current Bookings
Restaurant button, signed as a restuarant, and you look at the bookings people have made to your restautant. This could be a place where people implement authentication, if you were so inclined. 

## Coding Conventions

We followed Airbnb, with some exceptions, as opposed to double quotes instead of single. We ensured we were following coding conventions through the use of ESLint. 

## Login
For both customer and restaurant