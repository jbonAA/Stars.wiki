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
        
        * user `has_many` reviews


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

        * review `belongs_to` user
        * review `belongs_to` restaurant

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
