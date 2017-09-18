# React Component Hierarchy

## Functional Component Hierarchy
+ `Root`
  + `App`
    + `NavBar`
    + `MainPage`
    + `Footer`

***

## NavBar
+ `NavBar`
  + Components:
    + `Search`
    + `SessionButtonsContainer` + `SessionButtons`
      + State: `session`

## Footer
+ `Footer`

**Note:** All other components are rendered inside of `MainPage`

***

## Users

+ `UserIndexContainer` + `UserIndex`
  + Route: `/#/users/:userId`
  + State: `stories`, `users`
  + Components:
    + `UserIndexItem`
      + State: `users[:id]`
    + `StoryIndexItem`
      + State: `stories[:id]`, `users[:id]`

__Note__: One user shown, and its authored stories.


## Stories
+ `StoriesIndexContainer` + `StoriesIndex`
  + Route: `/#/`, `/#/index`
  + State: `stories`, `users`
  + Components:
      + `StoriesIndexItem`
        + State: `stories[:id]`, `users[:id]`

__Note__: Stories rendered in list form need author icon & username


+ `StoryShowContainer` + `StoryShow`
  + Route: `/#/stories/:storyId`
  + State: `stories[:id]`, `users`, `users[:id]`
  + Components:
    + `CommentIndexContainer` + `CommentIndex`
      + State: `comments`
      + Components:
        + `CommentForm`
        + `CommentIndexItem`
          + State: `comments[:id]`

__Note__: Comments only appear in stories' show pages.


+ `StoryFormContainer` + `StoryForm`
  + Routes: `/#/stories/new`, `/#/stories/edit`
  + State:`errors.storyForm`


## Follows

+ `UserIndexContainer` + `UserIndex`
  + Route: `/#/follows`
  + State: `users`
  + Components:
    + `UserIndexItem`
      + State: `users[:id]`

__Note:__ Page similar to search, but rendered only with followed users.


## Bookmarks

+ `StoriesIndexContainer` + `StoriesIndex`
  + Route: `/#/bookmarks`
  + State: `stories`
  + Components:
    + `StoryIndexItem`
      + State: `stories[:id]`

__Note:__ Page similar to search, but rendered only with bookmarked stories.


## Session

+ `SessionFormContainer` + `SessionForm`
  + Route: `/#/login` and `/#/signup`
  + State: `errors.login`


## Search

+ `SearchIndexContainer` + `SearchIndex`
  + Route: `/#/search`
  + Components:
    + `UserIndexItem`
    + `StoryIndexItem`

__Note:__ Users rendered first, stories second.
