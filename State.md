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
        
        * users `has_many` reviews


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

        * restaurant `has_many` reviews

        reviews: {
            id: {
                title:
                description:
                restaurantId:
                userId:
                stars:
            }
        }

        * reviews `belongs_to` user
        * reviews `belongs_to` restaurant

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
