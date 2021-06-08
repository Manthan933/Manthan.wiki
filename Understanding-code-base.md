# Manthan
 Root folder containing all the files. 
> **server.js** : Entry point for server app.  
> **config** : Express app for server site(backend).  
> **middleware** : Express app for server site(backend).  
> **models** : contains mongoose schemas.  
> **routes/api** : contains all the express routes and APIs  
> **client** : React app for client site(frontend).
>> **public** : contains index.html and other static files.  
>> **src** : contains source files for react app.  
>>> **actions** : contains all the required redux actions.  
>>> **img** : contains all the images required.  
>>> **reducers** : contains all the required reducers.  
>>> **utils** : contains all the utility functions.   
>>> **components** : contains all the components.  
>>>> **auth** : 
## Development Practices

Whenever working on a new feature/hotfix/refactor, the first step is to make sure a corresponding issue exists. We then take this issue number and affix it to the branch name which we will use for development.

## Submitting Pull Requests

Once you've finished making your changes, submit a pull request (PR) to get your code into Manthan. Please take the time to check whether someone has already raised the issue you are solving. Thank you for your contributions!

Follow these rules when creating a PR:

1. **Follow the pull request template**: It's easier for a maintainer to reject a PR than it is for them to fill it out for you.
2. **Make PRs _self-contained_**: They should clearly describe what changes have taken place. A reviewer should (for the most part) be able to complete a review without having to look at other issues.
3. **Resolve all code review (CR) comments**: Treat comments as a todo list. Most PRs will require some edits before getting merged, so don't get discouraged if you have to make some changes!
4. **Reply when resolving CR comments**: When resolving a comment, reply with either "DONE" or "WON'T FIX because ...". A reviewer will unresolve a comment if they feel it's necessary.
