```javascript
{
  entities: {
    posts:{
       1:{
         id: 1,
         author_id: 2,
         title: 'Peace!',
         body: '......',
         photo_url: '......',
         category_id: 1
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
         authorId: 2,
         postId: 1,
         body: '......'
       }
    },
    categories:{
       1:{
         id: 1,
         name: 'health',
         subtitle: 'Articles to get ahead with your health',
         articleIds: []
       }
    }
  },
  ui: {
    modal: null/'open',
    loading: {
      indexLoading: true/false
    }
  },
  errors: {
    session: [],
    post: []
  },
  session: {
    currentUserId: 25
  }
}