Back to [[Home]]

# Install and Run

First ensure you have installed [Java 17](https://www.oracle.com/java/technologies/downloads/), [GraphViz](https://graphviz.org/download/), and [npm](https://nodejs.org/en/download/).

Clone this repository into a local directory.
```
git clone https://github.com/mr4002/PlantOML.git && cd PlantOML
```
Then, run the backend.
```
cd backend/plantoml-server
./mvnw spring-boot:run >backend.log &
cd ../..
```
Finally, run the frontend.
```
cd frontend
npm install
npm start >frontend.log &
cd ..
```

# Web view

Navigate to [plantoml.com](plantoml.com) or [localhost](http://localhost:3000/).

Click on the cloud icon in the top left.

Click "Choose File" and upload the root directory of an OML project (see [[here|Getting Started: New OML Project]]).

![Screenshot 2023-12-08 215556](https://github.com/mr4002/PlantOML/assets/79605824/c6043fe6-dbd4-4454-a974-81e829ab7e04)

From here, you can make edits to your OML project from within your browser, and generate diagrams by pressing the submit button in the bottom right. When you are done with your session, you can press the download button to save both your changes and the diagrams that were generated.

# VSCode view

1. From within VSCode, open the folder PlantOML/plantoml-extension/
2. Run `npm i`
3. Press F5
4. In the new window, open an OML project
5. Run the Visualize OML command from the command palette

Back to [[Home]]