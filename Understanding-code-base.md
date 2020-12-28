# Manthan
 Root folder containing all the files.
> **client** : React app for client site(frontend).
>> **node_modules** : contains required modules.  
>> **public** : contains index.html and other static files.  
>> **src** : contains source files for react app.  
>>> **actions** : contains all the actions using get/post request in api section.  
>>> **api** : contains get/post request to all required apis.  
>>> **assets** : contains static files as css, images, jss.  
>>> **components** : contains definitions of various components and forms.  
>>> **constants** : contains all the required constants.  
>>> **views** : contains app.js and all views (as main, classroom).  

> **server** : Express app for server site(backend).
>> **node_modules** : contains required modules.  
>> **controllers** : contains all controller function.  
>> **models** : contains mongoose schemas.  
>> **routes** : contains all the express routes.    

## Development Practices

Whenever working on a new feature/hotfix/refactor, the first step is to make sure a corresponding issue exists. We then take this issue number and affix it to the branch name which we will use for development.

## Submitting Pull Requests

Once you've finished making your changes, submit a pull request (PR) to get your code into Manthan. Please take the time to check whether someone has already raised the issue you are solving. Thank you for your contributions!

Follow these rules when creating a PR:

1. **Follow the pull request template**: It's easier for a maintainer to reject a PR than it is for them to fill it out for you.
2. **Make PRs _self-contained_**: They should clearly describe what changes have taken place. A reviewer should (for the most part) be able to complete a review without having to look at other issues.
3. **Resolve all code review (CR) comments**: Treat comments as a todo list. Most PRs will require some edits before getting merged, so don't get discouraged if you have to make some changes!
4. **Reply when resolving CR comments**: When resolving a comment, reply with either "DONE" or "WON'T FIX because ...". A reviewer will unresolve a comment if they feel it's necessary.
