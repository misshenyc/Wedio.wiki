```json
{
  entities: {
    wagers: {
      1: {
        id: ,
        title: ,
        description:
        user_id: ,
        group_id: ,
        karma_points:,
        due_date:,
        wager_choices: ,
      },
    },
    users: {
      1: {
        id: 1,
        handle: "peter",
        email: "peter@gmail.com",
        placed_wager_ids: [#, #],
      },
    karmas: {
      1: {
        id: 1,
        user_id: 1,
        group_id: null,
        total_points: 100,
      },
    messages: {
      1: {
        id: 1,
        body: "peter",
        author_id: 1,
        group_id: null,
      },
  ui: {
    loading: "true/false"
  },
  errors: {
    login: ["Incorrect username/password combination"],
  },
  session: { currentUserId: 1 }
}
```