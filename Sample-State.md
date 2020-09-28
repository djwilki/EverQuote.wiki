## Sample State:

    session: {
              1: {
                 id: 1,
                 username: justin.meyer,
                 email: justin.meyer@appacademy.io
                 }
              },
    entities: {
        users: {
                   1: {
                      id: 1,
                      username: justin.meyer,
                      email: justin.meyer@appacademy.io
                      }
               }
        notebooks: {
                   1: {
                      id: 1,
                      title: "App Academy Homework",
                      userId: 1
                      },
                   2: {
                      id: 2,
                      title: "Exercise",
                      userId: 1
                      },
                   3: {
                      id: 3,
                      title: "Shows To Watch",
                      userId: 1
                      }
                   },
        notes: {
                   1: {
                      id: 1,
                      title: "Docker Containers",
                      content: "<strong>THESE ARE HARD</strong>",
                      userId: 1,
                      notebookId: 1,
                      tags: [1, 3, 5]
                      },
                   2: {
                      id: 2,
                      title: "Bike Path",
                      content: "<em>First</em>, go to the park. <em>Then</em>, go to the store. <em>Finally</em>, go home.",
                      userId: 1,
                      notebookId: 2,
                      tags: [3, 4, 5]
                      },
                   3: {
                      id: 3,
                      title: "The Office",
                      content: "<strong>Toby is the Scranton strangler!</strong>",
                      userId: 1,
                      notebookId: 3,
                      tags: [2, 4, 6]
                      }
                 }
            }