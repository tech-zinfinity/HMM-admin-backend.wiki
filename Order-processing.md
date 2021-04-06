Request : 

`{
	"id":null,
	"custId":"604ddc5250e39a7349853ece",
	"transaction":{
		"paidByPhone":"7021009295",
		"paidByEmail":"rahulvarmaa624@gmail.com"
	},
	"items":[
		{
			"quantity":"2",
			"price":"200",
			"menu": {
				"id":"1616935690294-ddfa0848-2cfa-48ea-bc4e-6a0c27c4dca8",
				"title":"Chicken Biryani"
			}
		}
		]
		
}`

ULR : http://localhost:8080/order/placeOrder

Response : 
`{
    "code": "OK",
    "message": "Order created successfully",
    "body": {
        "id": null,
        "custId": "604ddc5250e39a7349853ece",
        "totalPrice": 200,
        "status": "DRAFT",
        "active": true,
        "stage": "DRAFTED",
        "transaction": {
            "id": "606c26fec9993f49fe7ff26b",
            "razorPayKey": "rzp_live_P6gucVzyP0BkEd",
            "razorPayPaymentId": null,
            "razorPaySignature": null,
            "amt": 200,
            "type": "INBOUND",
            "paidByPhone": "7021009295",
            "paidByEmail": "rahulvarmaa624@gmail.com",
            "paidTo": "SYSTEM",
            "currency": "INR",
            "success": false,
            "createdOn": null,
            "updatedOn": null,
            "rorderId": "order_GvaBbO7Qc5x2lu"
        },
        "items": [
            {
                "menu": {
                    "id": "1616935690294-ddfa0848-2cfa-48ea-bc4e-6a0c27c4dca8",
                    "title": "Chicken Biryani",
                    "description": null,
                    "cost": 0,
                    "picsUrls": null,
                    "veg": false,
                    "category": null,
                    "available": false,
                    "active": false
                },
                "price": 200,
                "quantity": 2
            }
        ],
        "createdOn": null,
        "updatedOn": null
    }
}`

For Model Response use Transaction and Order From entities 

