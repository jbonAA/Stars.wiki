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
