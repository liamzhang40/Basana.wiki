```
{ 
 entities: {
    users: {
      12: {
        id: 12,
        username: "Liam",
        imgUrl: "http://maxpixel.freegreatpicture.com/static/photo/1x/Wildlife-Tropical-Pet-Colorful-Macaw-Parrot-Bird-410144.jpg",
        teamIds: [12,34,56,34]
      },
      23: {
        id: 23,
        username: "Josh",
        imgUrl: "https://cdn.pixabay.com/photo/2013/11/03/14/56/bird-204842_960_720.jpg",
        teamIds: [3,75,2,7]
      },
      44: {
        id: 44,
        username: "Ben",
        imgUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg"
      },
      57: {
        id: 57,
        username: "Chris",
        imgUrl: "https://cdn.pixabay.com/photo/2013/12/29/03/47/hawk-234999_960_720.jpg",
        teamIds: [21]
      }
    },
    teams: {
      1: {
        id: 1,
        memberIds: [3,4,65,87],
        projectIds: [2,4,3,42]
      }
      2: {
        id: 2,
        memberIds: [3,7,4,56]
        projectIds: [87,43,63,2]
      }
      3: {
        id: 3,
        memberIds: [5,8,4,2,64]
        projectIds: [5,2,6]
      }
    },
    projects: {
      1: {
        id: 1,
        creatorId: 23,
        name: "Asana clone",
        description: "A functional clone website of Asana",
        privacy: false,
        taskIds: [23,12,6,4]
      },
      2: {
        id: 2,
        creatorId: 44,
        name: "Soundcloud clone",
        description: "A functional clone website of Soundcloud",
        privacy: true,
        taskIds: [764,6,3]
      },
      3: {
        id: 3,
        creatorId: 12,
        name: "Clinic office",
        description: "A website of internal medicine office",
        privacy: true,
        taskIds: [7,4,3,2]
      }
    },
    tasks: {
      1: {
        id: 1,
        projectId: 2,
        assigneeId: 23,
        name: "create schema",
        body: "create migration file and table columns",
        dueDate: 2018/02/02
      },
      2: {
        id: 2,
        projectId: 3,
        assigneeId: 30,
        name: "find middleware",
        body: "create own middleware if packages can be found",
        dueDate: 2018/02/30
      },
      3: {
        id: 3,
        projectId: 3,
        assigneeId: 28,
        name: "make test case",
        body: "write rpsecs for unit tests",
        dueDate: 2018/05/07
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    signup: ["Password length shorter than 6"]
    login: ["Incorrect username/password combination"],
    projectForm: ["Project name cannot be blank"],
  },
  session: { id: 57 }
}
```