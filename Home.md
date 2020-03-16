# Welcome to the Moogle wiki!
Moogle is the music google , it's a search engine that uses **Deezer api** to show 10 songs of and artist you choose with 30 seconds preview .

# How to use it ?
very simple , just type the artist name in the input and click search , click on any song to listen to the preview .

# How it works ?
* The app takes the user input and send it as request to the Deezer api then take the JSON response and map it to the components.
* the app uses high order component (HOC) to display different color of the Moogle logo each time you refresh the page.