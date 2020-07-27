```json
{
  entities: {
    videos: {
      1: {
        id: 1,
        title: "doggos",
        description: "gimme chimkens now very impawtant"
        creatorId: 1,
        likerCounts: 300,
        dislikerCounts: 200,
        commentIds: [2,3]
      },
      2: {
        id: 2,
        title: "kittens",
        description: "call me meow lord humans"
        creatorId: 2,
        likerCounts: 3,
        dislikerCounts: 1,
        commentIds: [1,3]
      },
      3: {
        id: 3,
        title: "gold fish",
        description: "what did you say 7 seconds ago?"
        creatorId: 3,
        likerCounts: 10,
        dislikerCounts: 20,
        commentIds: [1,2],
      }
    },
    users: {
      1: {
        id: 1,
        username: "dog_master",
        email: "ilovedogs@gmail.com",
        ownedVideos: [1],
        likedVideos: [3],
        dislikedVideos: [2],
        commentedVideos: [2,3],       
      },
      2: {
        id: 2,
        username: "cat_master",
        email: "ilovecats@gmail.com",
        ownedVideos: [2],
        likedVideos: [3],
        dislikedVideos: [1],
        commentedVideos: [1,3],       
      },
      3: {
        id: 3,
        username: "fish_master",
        email: "ilovefish@gmail.com",
        ownedVideos: [3],
        likedVideos: [1,2],
        dislikedVideos: [],
        commentedVideos: [1,2],       
      },
    comments: {
      1: {
        id: 1,
        body: "woof woof",
        video_id: 1    
      },
      2: {
        id: 2,
        body: "meow",
        video_id: 2       
      },
      3: {
        id: 3,
        body: "blurb",
        video_id: 3      
      },
  },
  ui: {
    loading: "true/false"
    modal: "true/false"
  },
  errors: {
    login: ["Incorrect username/password combination"],
    VideoUploadForm: ["Video title cannot be blank"],
  },
  session: { currentUserId: 1 }
}
```