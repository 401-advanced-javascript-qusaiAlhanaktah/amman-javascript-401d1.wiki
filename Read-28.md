# Props and State

## What does setState do?
**setState() schedules an update to a component’s state object. When state changes, the component responds by re-rendering.**

## What is the difference between state and props?
**props (short for “properties”) and state are both plain JavaScript objects. While both hold information that influences the output of render, they are different in one important way: props get passed to the component (similar to function parameters) whereas state is managed within the component (similar to variables declared within a function).**

### Why is setState giving me the wrong value?
**In React, both this.props and this.state represent the rendered values, i.e. what’s currently on the screen.**

_Calls to setState are asynchronous - don’t rely on this.state to reflect the new value immediately after calling setState. Pass an updater function instead of an object if you need to compute values based on the current state (see below for details)._

### Why doesn’t React update this.state synchronously?
**As explained in the previous section, React intentionally “waits” until all components call setState() in their event handlers before starting to re-render. This boosts performance by avoiding unnecessary re-renders.**

**However, you might still be wondering why React doesn’t just update this.state immediately without re-rendering.**

####  There are two main reasons:

1. This would break the consistency between props and state, causing issues that are very hard to debug.
2. This would make some of the new features we’re working on impossible to implement.
