```js
{
  entities: {
    hikes: {
      1: {
        id: 1,
        name: "Wildcat Peak Trail",
        difficulty: "Moderate",
        trail_conditions: ["Muddy", "Rocky"],
        activity_type: ["Hiking", "Running", "Views", "Kid-friendly", "No dogs"],
        parkId: 21
      },
      2: {
        id: 2,
        name: "Inspiration Point Trail",
        parkId: 21
      },
      3: {
        id: 3,
        name: "Glacier Point to Half Dome",
        parkID: 37
      }
    },
    parks: {
      21: {
        id: 21,
        name: "Tilden Regional Park",
        state: "California"
      },
      37: {
        id: 37,
        name: "Yosemite National Park",
        state: "California"
      }
    }
  }
}