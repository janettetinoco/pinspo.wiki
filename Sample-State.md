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
      author_id: 3,
    },
    2: {
      id: 2,
      title: 'garden',
      description:'how to start a garden',
      link:'https://commonsensehome.com/wp-content/uploads/2017/03/gardening-for 
            beginners-2.jpg'
      author_id: 3,
    }
  }
  boards: {
    1: {
      id: 1,
      title: 'home',
      description:'home decor',
      author_id: 3,
    },
    2: {
      id: 2,
      title: 'Gardening',
      description:'starting a garden',
      author_id: 3,
    }
  }
  comments: {
    1: {
      id: 1,
      content: 'this is great!',
      pin_id: 5,
      author_id: 3,
    },
    2: {
      id: 2,
      content: 'just what i needed',
      pin_id: 6,
      author_id: 3,
    }
  }
  board_pins: {
    1: {
      id: 1,
      pin_id: 1,
      board_id: 1,
    },
    2: {
      id: 2,
      pin_id: 2,
      board_id: 2,
    }
  }
  user_followers: {
    1: {
      id: 1,
      follower_id: 1,
      followed_id: 3,
    },
    2: {
      id: 2,
      follower_id: 6,
      followed_id: 3,
    }
  }
  following_users: {
    1: {
      id: 1,
      follower_id: 3,
      followed_id: 2,
    },
    2: {
      id: 2,
      follower_id: 3,
      followed_id: 1,
    }
  }
  following_boards: {
    1: {
      id: 1,
      user_id: 3,
      board_id: 7,
    },
    2: {
      id: 2,
      user_id: 3,
      board_id: 15,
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