```
{
  entities: {
    projects: {
      1: {
        id: 1,
        userId: 11,
        featured: true,
        category: art,
        description: "Learn how to make a cthulu mask with this simple sculpting tutorial!"
        likerIds: [11, 25],
        assetIds: [46],
        stepIds: [760, 815, 850, 900, 925, 950],
        commentIds: [1928, 1829, 1792, 1847]
      },
      2: {
        id: 2,
        userId: 15,
        featured: false,
        category: craft,
        description: "A fun, easy leather wallet tutorial with a nifty sewing technique!"
        likerIds: [101, 75],
        assetIds: [54],
        stepIds: [70, 81, 50, 90, 25, 57],
        commentIds: [128, 829, 172, 847]
      },
    },
    users: {
      11: {
        id: 11,
        username: "GearMaster",
        authoredProjects: [15, 23],
        favoritedProjects: [14],
        imgURL: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg"
      },
      25: {
        id: 25,
        username: "LeatherMan",
        authoredProjects: [5, 9],
        favoritedProjects: [11, 17, 30],
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    commentForm: ["Comment cannot be blank"],
  },
  session: { currentUserId: 25 }
}
```