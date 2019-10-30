```javascript

    entities: {
        users: {
            id: {
                name: 
                email:
                location:
            }
        }

        business: {
            id: {
                name:
                description:
                website:
                location:
                stars:
                established:
                phone:
                claimed:
                hours:
                open:
            }
        }

        reviews: {
            id: {
                title:
                description:
                business_id:
                user_id:
                stars:
            }
        }

        dishes: {
            id: {
                title: 
                description: 
                business_id: 
                price: 
                stars:
            }
        }

        businessDishes: {
            id: {
                business_id:
                dish_id:
            }
        }

        userReviews: {
            id: {
                review_id:
                user_id:
            }
        }

        userBookmarks: {
            id: {
                user_id:
                business_id:
            }
        }

        businessReviews: {
            id: {
                review_id:
                business_id:
            }
        }

        ui: {
            loading: true/false
        }

        errors: {
            login: ["Incorrect username/password combination"],
            chirpForm: ["Chirp body cannot be blank"],
        }

        session: { 
            currentUserId: 
        }
    }
