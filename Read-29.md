# What is Composition?
**In React, composition is a natural pattern of the component model. It's how we build components from other components, of varying complexity and specialization through props. Depending on how generalized these components are, they can be used in building many other components.**

**Reducing Component Nesting With Composition**
**Let's say we are building a component AlbumCard. Each album card will have various information about the album including the name, songs, album cover, artist, genres, etc.**
**Composition With Higher-Order Components**
**A higher-order component is another pattern of the React component composition model. At a high-level view, it is just a function that takes in a component and creates a new, "enhanced" component from it.**

_It can be used when we have multiple components that may share some properties like functionality or data. The first instinct may be to derive those shared properties with inheritance. But as a general practice we don't do inheritance in React; we utilize composition instead._

_Reusing our example, let's say we want our SongCard component and AlbumCard to receive data on the ranking of all songs and albums so that we can display something with that data. First, since we're now handling data in these components, we may want to change them into class components._