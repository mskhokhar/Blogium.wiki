```javascript{
  entities: {
    posts:{
       1:{
         id: 1,
         author_id: 2,
         title: 'Peace!',
         body: '......',
         views: 23
       }
    },
    users:{
       2:{
         id: 2,
         username: 'nice_username',
         email: 'nice_email@email.com!',
         firstName: 'Nice',
         lastName: 'Name',
         authoredPosts: [1],
         followers:[]
       }
    },
    likes:{
       1:{
         id: 1,
         liker_id: 2,
         post_id: 1
       }
    },
    comments:{
       1:{
         id: 1,
         author_id: 2,
         post_id: 1,
         body: '......'
       }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: [],
    signup: [],
    postForm: []
  },
  session: {
    currentUserId: 25
  }
}