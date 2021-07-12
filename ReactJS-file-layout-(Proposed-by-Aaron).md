## Basics:

* The approach chose to work with ReactJS was the function approach to use React Hooks 
* All file extensions will be .js avoiding .jsx 
* The indentation will be 2 spaces. 
* expressions must end with ;

## This layout is proposed as a way to organize a ReactJS file in the repo and it's written from top to bottom of the file.

### -----File starts here-----

***

**Before default function**

1. import React-related stuff
```
import React from "react";`
import { useEffect, useState } from "react";
```
2. import 3rd-party modules-related stuff
```
import styled from "styled-components";
```
3. import styles-related stuff
```
import GlobalStyle from "../styles/GlobalStyle";
```
4. import components and local files
```
import { getUserDetails, createRoom } from "../components/FlowskipApi";
```
5. define constants and variables to be used in the function that can live out of it, like the default constants to be used in UseState Hook
```
//def stands for default
const defVotesToSkip = 2;
```

***
**here starts: --> _export default function component()_**

1. Declare React-related constants and variables, like the use of UseState
```
const [votesToSkip, setVotesToSkip] = useState(defVotesToSkip);
```
2. Declare the rest of the variables and constants that cannot be declared outside of the function scope
3. Set the react Hooks
> 
```
  useEffect(() => {
    if (url === "208") {
      setIsAlreadyAuthenticatedInSpotify(true);
    } else if (url !== "") {
      window.open(url, "_self");
    }
  }, [url]);
```
4. Set logic that will be needed before the return statement
> 
```
 if (localStorage.getItem("room_code") !== null) {
    // the user is already in a room, lets go to it
    history.push("room/" + localStorage.getItem("room_code"));
  }
```
5. Return statement here
> 5.1 The return will not have the renders, but the logic to render the correct state of the screen whenever is necessary or possible.
```
// Here we have 3 states: loading, configuration of the room and an invitation for those that doesn't have spotify premium
return(
  <React.Fragment>
    {isReadyToCreateRoom && renderLoadingScreen()}
    {isPremium && !isReadyToCreateRoom && isSpotifyAuthenticated && renderConfigRoom()}
    {!isPremium && !isReadyToCreateRoom && isSpotifyAuthenticated && renderUpgradeToSpotifyPremium()}
  </React.Fragment>
)
```
6. Renders functions here
> 6.1 the functions will start with the word render
```
function renderLoadingScreen() {
  return <h1>Loading</h1>;
}
```
7. Remaining functions
> 
```
  function handleChange() {
    var input = document.getElementById("votes");
    input.addEventListener("input", function () {
      if (this.value.length > 2) {
        this.value = this.value.slice(0, 2);
      }
    });
    setVotesToSkip(/^\d+$/.test(input.value) ? input.value : defVotesToSkip);
  }
```
**here ends: --> _export default function component()_**
***
**After default function**
1. Other functions not related to the default React function (avoid)
2. Styles
3. Long comments
4. Authors and credits
***