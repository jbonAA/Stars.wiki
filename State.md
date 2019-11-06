```javascript

    entities: {
        users: {
            id: {
                first:
                last:
                email:
                zip:
            }
        }


        restaurant: {
            id: {
                name:
                description:
                website:
                city:
                state:
                zip:
                address:
                delivery:
                takeout:
                stars:
                established:
                phone:
                hours:
                open:
            }
        }

        reviews: {
            id: {
                title:
                description:
                restaurantId:
                userId:
                stars:
            }
        }

        ui: {
            loading: true/false
        }

        errors: {
            login: ["Incorrect username/password combination"],
        }

        session: { 
            currentUserId: 
        }
    }
