```javascript
{
  entities: {
    stocks: {
      1: {
        id: 1,
        name: 'Stock 1',
        ticker: 'ST1',
        description: 'description of stock 1',
      },
      2: {
        id: 2,
        name: 'Stock 2',
        ticker: 'ST2',
        description: 'description of stock 2',
      },
    },
    user: {
      id: 1,
      username: 'user1',
      email: 'user1@email.com',
      watchingIds: [1,2],
    },
    portfolio: {
      1 : {
        id: 1,
        user_id: 1,
        stock_id: 1,
        shares: 100,
        buy_date: 1/1/2019,
        buy_price: 32.00,
      },
      2 : {
        id: 2,
        user_id: 1,
        stock_id: 2,
        shares: 50,
        buy_date: 1/1/2019,
        buy_price: 7.00,
      },
    },
    ui: {
      loading: false,
    },
    errors: {
      login: ["Invalid credentials"],
      portfolioForm: ['Must include share count'],
    },
  }
}
```