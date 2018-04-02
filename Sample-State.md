```
const sampleState = {
  // Entities Slice
  entities: {

    // Users Sub-slice
    users: {
      2: {
        id: 2,
        first_name: "Vincent",
        last_name: "Adultman",
        email: "vincentadultman@businessfactory.com",
        buying_power: 1000000
      }
    },

    // Portfolios Sub-slice
    portfolios: {
      2: {
        id: 2,
        user_id: 2,
        value: 1000,

        // holdings are key-value pairs, where key is the asset_id,
        // and the value is the size (number of shares).
        // this object is dynamically updated by the Fills table.
        holdings: {
          2: 10
        }
      }
    },

    // Watchlists Sub-slice
    watchlists: {
      2: {
        id: 2,
        user_id: 2,

        // Watched assets are stored as an array of Asset.id values
        asset_id: [1192]
      }
    },

    // Fills Sub-slice
    fills: {
      1192: {
        id: 1192,
        asset_id: 1,
        portfolio_id: 2,
        price: 100,
        size: 10,
        side: "buy",
        timestamp: 1519211811670
      }
    },

    // Assets Sub-slice
    assets: {
      1: {
        id: 1,
        symbol: "ECORP",
        name: "E Corp",
        description: "E Corp is a multinational conglomerate that makes..",
        ceo: "Phillip Price",
        num_employees: 231000,
        year_founded: 1901,
        headquarters: "New York, NY",
        latestPrice: 100
      }
    }
  },

  // UI Slice
  ui: {
    loading: true/false
  },

  // Errors Slice
  errors: {
    login: ["Password does not match email"],
    tradeForm: ["You do not have enough buying power."]
  },

  // Session Slice
  session: {
    id: 100,
    email: "test@test.com"
  }
};
```