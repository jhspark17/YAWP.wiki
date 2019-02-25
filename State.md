---
  ```js
{
entities: {
  users: {
    1: {
      id: 1,
      first_name: 'Sam',
      last_name:  'Seaborn',
      email: 'seaborn@email.com'
      },
   2:  {
      id: 2,
      first_name: 'Joshua',
      last_name:  'Lyman',
      email: 'Lyman@email.com'
      },
   3:  {
      id: 3,
      first_name: 'CJ',
      last_name:  'Cregg',
      email: 'Cregg@email.com'
      },
   4:  {
      id: 4,
      first_name: 'Toby',
      last_name:  'Ziegler',
      email: 'Ziegler@email.com'
      }, 
 },

  Business: {
    1: {
      id: 1,
      business: American
      address: 11 USA Drive,
      price: $$,
      phone_number: 415-555-5555,
      description: burgers & fries,
      website: 'america.com'
    },
    2: {
      id: 2,
      business: Korean
      address: 12 Korean Drive,
      price: $$$$,
      phone_number: 415-222-2222,
      description: Kimchi,
      website: 'Korea.com'
    },
   3: {
      id: 3,
      business: Mexican
      address: 13 Mexican Drive,
      price: $$$,
      phone_number: 415-333-3333,
      description: Tacos & Quesadillas,
      website: 'Mexico.com'
    },

  },
  Reviews: {
    1: {
      id: 1,
      user_id: 2,
      business_id: 2,
      body: "I love it"
      rating: 5
    }
    2: {
      id: 2,
      user_id: 3,
      business_id: 1,
      body: "I hate it",
      rating: 2,
    }
    3: {
      id: 3,
      user_id: 1,
      business_id: 3,
      body: "Its alright",
      rating: 3
    }
  }
}
}
```
