
{
  entities: {
    products: {
      1: {
        id: 1,
        name: "capisco chair",
        type: "chair",
        description: 'Capisco’s award - winning design offers a variety of healthy and active sitting postures, making it the perfect complement to an adjustable standing desk.'
      },
      2: {
        id: 2,
        name: "jarvis bamboo standing desk",
        type: "table",
        description: 'A popular favorite among our craft- and earth-conscious customers. Customize your workspace with our beautiful, eco-friendly bamboo on our best reviewed, customer-adored Jarvis frame.' 
      },
      3: {
        id: 3,
        name: 'wire management kit'
        type: "accessory",
        description: 'Our Fully surge protector provides all the power you’ll need, while low-profile WireTamers keep everything neat and out of the way.'
      }
    },

    user: {
      11: {
        id: 11,
        email: "test11@gmail.com",
      },
      2: {
        id: 2,
          email: "test2@gmail.com",
      },
      9: {
        id: 9,
          email: "test9@gmail.com",
      }
    },  

    cart: {
      10: {
        buyer_id: 11,
        quantity: 0,
        total_cost: 0
      },
      15: {
        buyer_id: 7,
        quantity: 2,
        total_cost: 900
      },
      20: {
        buyer_id: 2,
        quantity: 6,
        total_cost: 1050
      }
    },

    review: {
      10: {
        author_id: 11,
        product_id: 2,
        score: 5,
        comment: 'Best product ever made.'
      },
      15: {
        author_id: 71,
        product_id: 35,
        score: 3,
        comment: 'Mediocre product ever made.'
      },
      20: {
        author_id: 19,
        product_id: 25,
        score: 4,
        comment: 'I like this.'
      }
    },

      ui: {
        loading: true / false
      },
      errors: {
        login: ["Incorrect email/password combination"]
      },
    session: { currentUserId: 25 }
  }
}    