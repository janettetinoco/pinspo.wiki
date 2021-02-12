``` javascript
{
entities: {
  users: {
    3: {
      id: 3,
      username: 'Andy',
      age: 23,
      email: 'andy_k123@gmail.com'
      }
  },
  pins: {
    1: {
      id: 1,
      title: 'desk',
      description:'classic wooden desk',
      link:'https://i.pinimg.com/originals/be/8b/dc/be8bdc9702593767148b2124839f9eb1.jpg'
      authorId: 3,
    },
    2: {
      id: 2,
      title: 'garden',
      description:'how to start a garden',
      link:'https://commonsensehome.com/wp-content/uploads/2017/03/gardening-for 
            beginners-2.jpg'
      authorId: 3,
    }
  },
  boards: {
    1: {
      id: 1,
      title: 'home',
      description:'home decor',
      authorId: 3,
    },
    2: {
      id: 2,
      title: 'Gardening',
      description:'starting a garden',
      authorId: 3,
    }
  },
  comments: {
    1: {
      id: 1,
      content: 'this is great!',
      pinId: 5,
      authorId: 3,
    },
    2: {
      id: 2,
      content: 'just what i needed',
      pinId: 6,
      authorId: 3,
    }
  },
  boardPins: {
    1: {
      id: 1,
      pinId: 1,
      boardId: 1,
    },
    2: {
      id: 2,
      pinId: 2,
      boardId: 2,
    }
  },
  userFollowers: {
    1: {
      id: 1,
      followerId: 1,
      followedId: 3,
    },
    2: {
      id: 2,
      followerId: 6,
      followedId: 3,
    }
  },
  followingUsers: {
    1: {
      id: 1,
      followerId: 3,
      followedId: 2,
    },
    2: {
      id: 2,
      followerId: 3,
      followedId: 1,
    }
  },
  followingBoards: {
    1: {
      id: 1,
      userId: 3,
      boardId: 7,
    },
    2: {
      id: 2,
      userId: 3,
      boardId: 15,
    }
},
session: {
  currentUser: 3
},
ui: {
  modalOpen: true
},
errors: {
  userErrors: ["Incorrect username/password"],
  boardErrors: ["Board title cannot be blank"],
  pinErrors: ["Pin title cannot be blank"],
}
}```