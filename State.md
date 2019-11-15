```javascript

    entities: {
        users: {
            id: 1 {
                first: "Ronald",
                last: "Malkinson",
                email: "guest@aa.io",
                zip: "94019
            }
        }


        restaurant: {
            id: 1 {
                name: "Zazie",
                description: "Breakfast & Brunch, French",
                website: "zaziesf.com",
                city: "San Francisco",
                state: "CA",
                zip: "94127",
                address: "941 Cole St",
                delivery: true,
                takeout: true,
                stars: 0,
                phone: "(415) 564-5332",
                hours: [
                      "Mon: 8:00 am - 2:00 pm",
                      "Tue: 8:00 am - 2:00 pm",
                      "Wed: 8:00 am - 2:00 pm", 
                      "Thu: 8:00 am - 2:00 pm", 
                      "Fri: 8:00 am - 2:00 pm", 
                      "Sat: 9:00 am - 3:00 pm", 
                      "Sun: 9:00 am - 3:00 pm" 
                     ]
            }
        }

        reviews: {
            id: 1 {
                title: "Enjoyed the food!",
                description: "I especially liked the sandwiches...",
                restaurantId: 1,
                userId: 1,
                stars: 5
            }
        }

        ui: {
            loading: true/false
        }

        errors: {
            login: ["Incorrect username/password combination"]
        }

        session: { 
            currentUserId: 5
        }
    }
