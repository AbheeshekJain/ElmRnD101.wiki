
This is Elm Architecture tutorial for Buttons 
with additional exercise as 
"
### Exercise: 
One cool thing about The Elm Architecture is that it is super easy to extend as our product requirements change. Say your product manager has come up with this amazing "reset" feature. A new button that will reset the counter to zero.

### Hint: 
To add the feature you come back to the Msg type and add another possibility: Reset. You then move on to the update function and describe what happens when you get that message. Finally you add a button in your view.

See if you can implement the "reset" feature!

"


So this is the code I modified to add Reset button for the counter 
(http://localhost:8000/elm-architecture-tutorial/examples/incrdecr.elm)
### Code
module Main exposing (main)

-- import all main

import Browser
import Html exposing (Html, button, div, text)
import Html.Events exposing (onClick)



-- this is counter


initcounter =
    0


type Msg
    = Incr
    | Decr
    | Reset



-- this is Update


update msg counter =
    case msg of
        Incr ->
            counter + 1

        Decr ->
            counter - 1

        Reset ->
            0



-- this is View


view counter =
    div []
        [ button [ onClick Decr ] [ text "-1 from the counter" ]
        , div [] [ text (String.fromInt counter) ]
        , button [ onClick Incr ] [ text "+1 to the counter" ]
        , button [ onClick Reset ] [ text "Reset the counter" ]
        ]



-- this is main


main =
    Browser.sandbox { init = initcounter, view = view, update = update }

