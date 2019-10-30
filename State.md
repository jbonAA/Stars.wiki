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
    }
