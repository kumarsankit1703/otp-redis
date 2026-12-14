Three URL we have to make to test OTP implementation 
1. POST -  localhost:3000/otp with {"phone" : "1234567890"}
2. POST -  localhost:3000/otp/verify with {"Phone" : "1234567890", "otp" : "12332"}
3. GET -  localhost:3000/otp/1234567890/ttl ----> here 1234567890 is actual Phone NUMBER 