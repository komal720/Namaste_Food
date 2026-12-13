
 two type export/import 

 default
 import default component


 named 
 import {component} from "path";

imp
### **RestaurantCard.js – Short Explanation**

1. `resData` – Receives restaurant details through props.
2. `image` – Gets the restaurant image from the API.
3. `?.`**&#x20;(Optional chaining)** – Prevents errors if data is missing.
4. `||`**&#x20;(OR operator)** – Checks alternative values if one is unavailable.
5. `rating` – Gets the restaurant rating; otherwise shows `"N/A"`.
6. `image &&` – Displays the image only if it exists.
7. `resData.name` – Displays restaurant name.
8. `cuisines.join(", ")` – Displays cuisines separated by commas.
9. `cost_for_two` – Displays the price for two people.
10. `locality, city` – Displays restaurant location.
11. `export default` – Makes the component available to other files.

**In short:** `Body.js` fetches restaurant data, and `RestaurantCard.js` displays each restaurant's image, name, cuisines, rating, price and location.






Important concepts to remember for your Namaste React notes:
- useState – State Management
- useEffect – Side Effects
- fetch() – API Calling
- async/await – Asynchronous JavaScript
- filter() – Filtering Arrays
- map() – Rendering Lists
- onChange – Handling Input Events
- onClick – Handling Button Events
- Props – Passing Data Between Components
- Conditional Rendering – Showing UI Based on Conditions



  Code	Work
useParams()	URL se restaurant ID leta hai.
useState()	Menu, loading aur error manage karta hai.
useEffect()	Component load hone par API call karta hai.
fetchMenu()	API se menu data fetch karta hai.
async/await	API response ka wait karta hai.
try/catch	API errors handle karta hai.
finally	Loading stop karta hai.
setMenu(json)	API data state mein store karta hai.
map()	Restaurant sections aur food items display karta hai.
?.	Undefined data se error hone se bachata hai.
??	Price null/undefined hone par fallback deta hai.
Ternary operator	Veg / Non-Veg display karta hai.



//
Step-by-step summary
| Code | Work |
|---|---|
| useNavigate() | Ek page se doosre page par navigate karta hai. |
| resData | Parent component se restaurant data receive karta hai. |
| image | Restaurant ki image URL find karta hai. |
| rating | Restaurant ki rating find karta hai. |
| handleClick() | Restaurant menu page open karta hai. |
| onClick | Card click event handle karta hai. |
| ?. | Optional chaining hai. |
| || | Fallback value provide karta hai. |
| join() | Cuisines array ko string mein convert karta hai. |
| typeof | Data type check karta hai. |
| stopPropagation() | Event bubbling ko stop karta hai. |
| export default | Component ko doosri files mein use karne deta hai. |



Important React concepts
1. Props: Parent se child component mein data pass karna.
2. useNavigate: Page navigation.
3. Destructuring: Object se values extract karna.
4. Conditional Rendering: Image available hone par show karna.
5. Event Handling: Card aur button click handle karna.
6. Template Literals: Dynamic URL create karna.





//

| Code                    | Work                                        |
| ----------------------- | ------------------------------------------- |
| `React`                 | React components use karne ke liye.         |
| `ReactDOM`              | React app ko browser mein render karta hai. |
| `createBrowserRouter()` | Different routes create karta hai.          |
| `RouterProvider`        | Application mein router provide karta hai.  |
| `Outlet`                | Child routes render karta hai.              |
| `AppLayout`             | Common layout (Header + Outlet) banata hai. |
| `index: true`           | Default Home page define karta hai.         |
| `path`                  | URL define karta hai.                       |
| `element`               | Component render karta hai.                 |
| `errorElement`          | Routing error show karta hai.               |
| `:resId`                | Dynamic restaurant ID leta hai.             |
| `createRoot()`          | React root create karta hai.                |
| `root.render()`         | React application render karta hai.         |


### **Important Interview Questions**

1. **What is Outlet?** – Child routes ko render karta hai.
2. **What is use of RouterProvider?** – Router ko application mein provide karta hai.
3. **What is createBrowserRouter?** – Application ke routes define karta hai.
4. **What is Dynamic Routing?** – URL mein dynamic ID pass karna.
5. **What is index route?** – Default child route.


- filter() returns elements that satisfy a condition.
- map() is used to display elements.
- sections contains your menu categories.
- section.items contains the food items.


//redux


1. useDispatch() – Sends an action to Redux.
2. useSelector() – Reads data from Redux Store.
const cartItems = useSelector((store) => store.cart.items);


3. createSlice() – Creates Redux state and reducers.
4. configureStore() – Creates the Redux store.
5. Provider – Makes Redux Store available throughout the React component tree.
6. action.payload – Contains the data sent through dispatch.
7. useContext() – Accesses shared Context API data.
8. useState() – Manages local component state.
9. useEffect() – Handles side effects after rendering.
10. Outlet – Displays the matched child route.


2. Dispatcher
- Sends action to Redux Store.
- Action bhejne ke liye dispatch() use hota hai.
3. Reducer
- Updates the state.
- State ko update karne ka kaam karta hai.
- Takes state and action.
4. Slice
- Collection of Redux logic for one feature.
- Contains name, initialState and reducers.
5. Selector
- Reads data from Redux Store.
- Store se data nikalne ke liye useSelector() use hota hai.