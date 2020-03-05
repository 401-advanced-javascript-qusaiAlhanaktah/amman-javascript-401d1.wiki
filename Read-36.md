# Redux 
**Redux is a predictable state container for JavaScript apps.**

## Redux Toolkit
Redux itself is small and unopinionated. We also have a separate addon package called Redux Toolkit, which includes some opinionated defaults that help you use Redux more effectively. It's our official recommended approach for writing Redux logic.

RTK includes utilities that help simplify many common use cases, including store setup, creating reducers and writing immutable update logic, and even creating entire "slices" of state at once.

Whether you're a brand new Redux user setting up your first project, or an experienced user who wants to simplify an existing application, Redux Toolkit can help you make your Redux code better.
If you're brand new to Redux and want to understand the basic concepts, see:

_The Motivation behind building Redux, the Core Concepts, and the Three Principles._
_The basic tutorial in the Redux docs_
_Redux creator Dan Abramov's free "Getting Started with Redux" video series on Egghead.io_
_Redux co-maintainer Mark Erikson's "Redux Fundamentals" slideshow and list of suggested resources for learning Redux_
_If you learn best by looking at code and playing with it, check out our list of Redux example applications, available as separate projects in the Redux repo, and also as interactive online examples on CodeSandbox._
_The Redux Tutorials section of the React/Redux links list. Here's a top list of our recommended tutorials:_
_Dave Ceddia's posts What Does Redux Do? (and when should you use it?) and How Redux Works: A Counter-Example are a great intro to the basics of Redux and how to use it with React, as is this post on React and Redux: An Introduction._
_Valentino Gagliardi's post React Redux Tutorial for Beginners: Learning Redux in 2018 is an excellent extended introduction to many aspects of using Redux._
_The CSS Tricks article Leveling Up with React: Redux covers the Redux basics well._
_This DevGuides: Introduction to Redux tutorial covers several aspects of Redux, including actions, reducers, usage with React, and middleware._
## Testing a React-Redux app using Jest and Enzyme
Jest was never considered and I was thinking of using either Mocha or Jasmine, as these were the two frameworks I was comfortable with as I have used them on projects related to AngularJS earlier.
But on further reading and research I decided to choose AVA due to it being simple to setup and ability to run in parallel. And I started using AVA till I stumbled upon this post, and that’s how I finally thought maybe I should try Jest
These were the points I loved about Jest:
I wanted some framework which could be easily setup and start testing. i.e spend minimum time to setup the framework for my project.
Ability to run tests in parallel. This is where Mocha loses the battle for me. Well for this example running the tests in parallel is trivial. But for a huge app with lot of tests, it will be quick if the tests could run in parallel.
Snapshot testing. This is a really cool feature I like. This helps me in reducing the number of tests I have to write as I just create a snapshot and if anything changes in my component, I will get an error when the snapshot is generated the next time.
Jest uses Jasmine for assertion and since I have used Jasmine earlier, it was easy to write tests for me.
Code coverage is available right out of the box.
In-built Manual mocking (Haven’t tried yet)
When Jest was introduced, it was considerably slow and it was kind of over engineered.
But come 2016, and Facebook did a really good job in revamping Jest and I think in the coming months Jest will gain a lot of popularity. Below is from the Jest blog