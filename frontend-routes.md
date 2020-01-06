Components are rendered under these root components:
* `Root`
  * `App`
  * `NavBar`
  * `MainComponents...`
  * `Footer`

Main Components are rendered under the following routes:
* `/`
  * `splash`
* `/signin`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/posts`
  * `PostIndex`
    * `PostIndexItem`
`/users/:userId`
  * `ProfileComponent`
* `/posts/new`
  * `PostForm`
