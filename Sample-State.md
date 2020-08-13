```javascript
{
       entities: {
	    users: {
		1: { 
		   id: 1,
		   email: "shanelle@gmail.com",
		   firstName: "Shanelle",
		   lastName: "Vee"
	        },
		2: {
		   id: 2,
		   email: "ayce@gmail.com",
		   firstName: "Ayce",
		   lastName: "El"
		}
	     },
             products: {
		1: { 
		   id: 1, 
                   name: "Gentle Facial Cleansing Milk",
		   category: "Skin",
                   subCategory: "Cleanse"
		},
		2: { 
		   id: 2,
		   name: "Shine",
		   category: "Hair",
                   subCategory: "Groom"
		},
		3: { 
		   id: 3,
		   name: "Herbal Deodorant",
		   category: "Body & Hand",
                   subCategory: "Personal Care"
		},
                4: {
                   id: 4,
		   name: "Marrakech Intense Perfum",
		   category: "Fragrance"
                }
	     },
             cartItems: {
		1: { 
		   id: 1,
		   userId: 1,
		   productId: 1,
		   quantity: 4,
 		},
		2: { 
		   id: 2,
		   userId: 2,
		   productId: 2,
		   quantity: 8,
 		}	
	     },
       },
       ui: {
	  loading: true/false
	     },
       errors: {
          login: [“Incorrect username/password combination”]
	     },
       session: {
          session: { currentUserId: 1 }
       }
}
```