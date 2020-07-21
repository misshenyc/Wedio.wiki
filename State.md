```json
{
  entities: {
    videos: {
      1: {
        id: 1,
        title: "doggos",
        description: "samoye - cuttiest doggo in the entire universe"
        creatorId: 1,
        likerIds: [3],
        dislikerIds: [2],
        commenterIds: [2,3],
      },
      2: {
        id: 2,
        title: "kittens",
        description: "call me my lord humans"
        creatorId: 2,
        likerIds: [3],
        dislikerIds: [1],
        commenterIds: [1,3],
      },
      3: {
        id: 3,
        title: "gold fish",
        description: "what did you say 7 seconds ago?"
        creatorId: 3,
        likerIds: [1,2],
        dislikerIds: [],
        commenterIds: [1,2],
      }
    },
    users: {
      1: {
        id: 1,
        username: "dog_master",
        ownedVideos: [1],
        likedVideos: [3],
        dislikedVideos: [2],
        commentedVideos: [2,3],       
      },
      2: {
        id: 2,
        username: "cat_master",
        ownedVideos: [2],
        likedVideos: [3],
        dislikedVideos: [1],
        commentedVideos: [1,3],       
      },
      3: {
        id: 3,
        username: "fish_master",
        ownedVideos: [3],
        likedVideos: [1,2],
        dislikedVideos: [],
        commentedVideos: [1,2],       
      }
  },
  ui: {
    loading: "true/false"
  },
  errors: {
    login: ["Incorrect username/password combination"],
    VideoUploadForm: ["Video title cannot be blank"],
  },
  session: { currentUserId: 1 }
}
```