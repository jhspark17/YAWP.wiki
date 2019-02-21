---
  ```js
{
entities: {
  users: {
    1: {
      id: 1,
      name: 'Darren',
      username: 'dyong',
      email: 'dyong@aaonline.io'
      profile_picture: 'p
      },
    2: {
      id: 2,
      name: 'Dean',
      username: 'bradleysDad'
      email: 'bradleysDad@aaonline.io'
      reviews: [1, 2, 3, 4]
      }
    3:{
      id: 3,
      name: 'Yoni',
      username: 'pokemonMaster'
      email: 'pokemonMaster@aaonline.io'
      }
    4:{
      id: 4,
      name: 'Jessie',
      username: 'gridIsSick'
      email: 'gridIsSick@aaonline.io'
      } 

  },
  Business: {
    1: {
      id: 1,
      review_id: 11,
      title: American,
      address: 11 USA Drive,
      phone_number: 415-555-5555,
      description: burgers & fries,
      website: 'america.com'
    },
    2: {
      id: 2,
      review_id: 12,
      title: Korean,
      address: 12 Korean Drive,
      phone_number: 415-111-1111,
      description: Kimchi & BBQ,
      website: 'korea.com'
    },
    3: {
      id: 3,
      review_id: 13,
      title: Mexican,
      address: 13 Mexican Drive,
      phone_number: 415-222-2222,
      description: Tacos & Quesadilla,
    },

  },
  Reviews: {
    1: {
      id: 1,
      user_id: 2,
      business_id: 2,
      body: "I love it"
    }
    2: {
      id: 2,
      user_id: 3,
      business_id: 1,
      body: "I hate it"
    }
    3: {
      id: 3,
      user_id: 1,
      business_id: 3,
      body: "Its alright"
    }
  }
}
}
```
