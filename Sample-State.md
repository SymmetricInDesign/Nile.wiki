```javascript
{   
    entities: {
        products: {
            1: {
                id: 1,
                name: "32-inch Smart HD TV",
                details: "this smart tv delivers 1080p FHD resolution",
                price: 342.99,
                category: 'Electronics'
            },
            2: {
                id: 2,
                name: "Mesh Task Computer Chair with 2-Way Adjustable Arms",
                details: "This ergonomic chair helps you work more comfortably and with great support",
                price: 130.29,
                category: 'Furniture'
            }
        },
        users: {
            15: {
                id: 15,
                username: "amazin",
                email: "amazin24@email.com"
            },
            25: {
                id: 25,
                username: "pharaoh",
                email: "cat_man@nile.edu"
            }
        },
        reviews: {
            1: {
                id: 1,
                author_id: 15,
                product_id: 1,
                title: "Great product",
                body: "Amazing picture quality at an affordable price.",
                rating: 4.5
            },
            2: {
                id: 2,
                author_id: 15,
                product_id: 2,
                title: "Trash chair",
                body: "Broke as soon as I sat in it. Very soft landing though! D+!",
                rating: 1.5
            }
        },
        categories: {
            1: {
                id: 1,
                name: "Furniture",
                description: "For all of your furniture needs"
            },
            2: {
                id: 2,
                name: "Electronics",
                description: "For all of your streaming, gaming, and working needs"
            }
        },
        cart_items: {
            1: {
                id: 1,
                user_id: 1,
                product_id: 2,
                quantity: 2
            }
        }
    },
    ui:{
        loading: true/false,
        modal: true/false
    },
    errors: {
        login: ["Incorrect username and/or password"],
        signup: ["Password must be at least 8 characters long"],
        checkout: ["cannot check out when cart is empty"]
    },
    session: {
        currentUserId: 2
    }
}