```javascript
{   
    entities: {
        products: {
            1: {
                id: 1,
                name: "32-inch Smart HD TV",
                details: "this smart tv delivers 1080p FHD resolution",
                seller_id: 15,
                price: 342.99,
                category: 'Electronics'
            },
            2: {
                id: 2,
                name: "Mesh Task Computer Chair with 2-Way Adjustable Arms",
                details: "This ergonomic chair helps you work more comfortably and with great support",
                seller_id: 25,
                price: 130.29,
                category: 'Home and Kitchen'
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
                rating: 4.5
            },
            2: {
                id: 2,
                author_id: 15,
                product_id: 2,
                rating: 2.0
            }
        }
        carts: {
            1: {
                id: 1,
                owner_id: 15,
                total_price: 45.72,
                item_count: 2
            },
            2: {
                id: 2,
                owner_id: 25,
                total_price: 6456.37,
                item_count: 15
            }
        },
        cart_items: {
            1: {
                id: 1,
                cart_id: 1,
                product_id: 2,
                total_price: 260.58,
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