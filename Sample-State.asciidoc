# 
***
Sample State

 ``{ 
    entities: {  
        users: {  
            1: {  
                id: 1  
                email: "twinner@gmail.com"  
                age: 20  
                name: "Jane Doe"  
                username: "doe_a_deer"  
            },  
            2: {  
                id: 2  
                email: "twinnerwinner@gmail.com"  
                age: 34  
                name: "John Smith"  
                username: "iHeartPocahontas"  
            }  
        },  
        follows: {
            1: {
                followerId: 2,
                followedId: 1
            }
        },
        boards: {
            1: {
                userId: 1,
                name: "Forrest Things",
                description: "Ideal forrest inspo",
            }
        },
        pins: {
            1: {
                userId: 1,
                title: "Maple Tree",
                description: "Japanese maple tree",
                link: ""
            }
        }
    },
    errors: {
        session: ["Invalid username or password"],
        pins: ["Title cannot be blank"],
        boards: ["Title cannot be blank"]
    },  
    session: { 
        currentUserId: 1
    },
    ui: {
        modal: "login"
    }
 }``