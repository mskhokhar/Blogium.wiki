Components are rendered under these root components:
* `Root`
  * `App`
  * `Modals`
  * `navBarComponent`
  * `MainComponents...`
  * `footerComponent`

Main Components are rendered under the following routes:
* `/`
  * `homeComponent`
  * `loginFormComponent`
  * `signupForm`

* `/feed`
  * `feedComponent`
  * `popularPostComponent`
  * `editorPicksComponent`
  * `/feed/:postId`
    * `feedItemComponent`
    * `/feed/:postId/update`
      * `updatePostComponent`
  * `/feed/new`
    * `NewFeedItemComponent`

* `/users/:userId`
  * `ProfileComponent`

