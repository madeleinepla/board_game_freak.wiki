```

{
  entities: {
    lists: {
      1: {
        id: 1,
        title: "Best Games for Kids
        body: "This is all the best family games",
        authorId: 1,
      },
      2: {
        id: 2,
        title: "Games I never want to play again"
        body: "These games were terrible. 0 Stars.",
        authorId: 2,
      }
    },
    users: {
      1: {
        id: 1,
        username: "monopoly_man"       
      },
      2: {
        id: 2,
        username: "get_a_cluedo"
      }
    },
    list_likes: {
        1: {
           id: 1, 
           userId: 2,
           listId: 1
        }
    },
    list_comments: {
        1: {
           id: 1,
           body: "What a great list", 
           userId: 2,
           listId: 1
        }
    },
    list_items: {
        1: {
           id: 1,
           title: "Candy Land"
           body: "This game is my daughter's favorite", 
           userId: 2,
           listId: 1
        }
    }
  },
  session: {
    id: null,
  },
  ui: {
    modalOpen: true
  },
  errors: {
    session: ["Invalid credentials"]
  }
}

```