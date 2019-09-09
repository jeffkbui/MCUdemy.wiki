```{
  {
     entities: {
        users: {
            1: {
                id: 1,
                first_name: 'Jeffrey',
                last_name: 'Bui',
                email: 'jeffreykbui@gmail.com',
                instructor_id: 1,
                bought_courses: [ 1, 5, 13, 35 ],
                taught_courses: [ 2, 10 ]
            },
            5: {
                id: 5,
                first_name: 'Vanessa',
                last_name: 'Chen',
                email: 'vanessa@appacademy.io',
                instructor_id: null,
                bought_courses: [ 2, 10 ],
                taught_courses: []
            }
        },
        courses: {
            1: {
                id: 1,
                title: 'App Academy Full-Stack',
                description: 'Become a Full-Stack Software Engineer in 16 weeks!',
                instructor_id: 3,
                enrolled_students: [ 3, 15, 16, 21, 28 ],
                price: 15.99,
                duration: '60 Hours'
            },
            2: {
                id: 2,
                title: 'Texas Holdem',
                description: 'Learn how to play Texas Holdem',
                instructor_id: 1,
                enrolled_students: [ 3, 14, 17, 21, 36 ],
                price: 10.99,
                duration: '40 Hours'
            }
        },
        lectures: {
            10: {
                id: 10,
                title: 'Introduction to Poker',
                body: 'The fundamentals of Texas Holdem start with the understanding of the math...',
                author_id: 1,
                duration: 60
            },
            11: {
                id: 11,
                title: 'Introduction to Poker Part 2',
                body: 'Now that we have learned about the math, we will now go into the rules...',
                author_id: 1,
                duration: 45
            },
            12: {
                id: 12,
                title: 'Understanding Your Opponents',
                body: 'Every person has styles of playing. Here is how to catch them...',
                author_id: 1,
                duration: 65
            }
        },
        reviews: {
            1: {
                id: 1,
                title: 'This course was alright',
                body: 'This Texas Holdem course was not even that good.',
                rating: 2,
                author_id: 5,
                course_id: 2
            }
        },
        cart: {
            21: {
                id: 21,
                owner: 2,
                courses: [ 2, 5, 10 ]
            }
        },
        wishlist: {
            9: {
                id: 9,
                owner: 1,
                courses: [ 21, 35, 37, 40 ]
            }
        }
    },
    ui: {
        loading: true/false
    },
    errors: {
        login: ["Invalid Username or Password"],
    },
    session: { 
        currentUserId: 25
    } 
}