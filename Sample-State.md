Sample state shape below:
```javascript
{
  entities: {

        users: {

            1: {
                id: 1,
                username: 'youngcitrus',
                email: 'youngcitrusbeats@gmail.com',
                imageUrl: 'http://www.google.com/images/profile_img.jpg'
            }
        },

        samples: {
            1: {
                id: 1,
                name: 'Piano Loop Em',
                packId: 1,
                likedByUser: True
            },
            2: {
                id: 2,
                name: 'Smooth Chords Cm',
                packId: 1,
                likedByUser: True
            },
            3: {
                id: 3,
                name: 'Hi-hat Loop Vibes',
                packId: 3,
                likedByUser: False
            },
        },

        samplePacks: {
            1: {
                id: 1,
                name: 'Lofi Hip-Hop Tool Kit',
                description: "Your favorite lofi drum breaks, loops, and jazzy chords",
                imageUrl: 'http://www.google.com/images/lofi_toolkit.jpg',
                likedByUser: True
            },
            2: {
                id: 2,
                name: 'RnB & Soul Pack',
                description: "A collection of smooth chords, soulful vocals, and drums that knock",
                imageUrl: 'http://www.google.com/images/rnb_soul_pack.jpg',
                likedByUser: False
            }
        },

        likedSamples: {
            10: {
                userId: 1,
                sampleId: 2
            },

            11: {
                userId: 1,
                sampleId: 3
            },

        likedPacks: {
            1: {
                userId: 1,
                packId: 1
            },

            2: {
                userId: 1,
                packId: 2
            },
        },

        collections {
            1: {
                id: 1,
                title: "Fire Drums",
                description: "Only the crispiest",
                userId: 1,
            },
        },
        
        collectionItems {
            1: {
                collectionId: 1,
                sampleId: 1,
            },

            2: {
                collectionId: 1,
                sampleId: 2,
            },
        },

    session: {
        currentUser: username,
        cart: { cartSamples: [1,2,3],
                cartSamplePacks: [1]
              }
    },

    errors: {
        sessionErrors: ["Invalid Username or Password", "Password must be at least 8 characters", "Username has already been taken", "Email is already registered"],
        collectionsErrors: ["Cannot add same sample to collection"]
    }
} 