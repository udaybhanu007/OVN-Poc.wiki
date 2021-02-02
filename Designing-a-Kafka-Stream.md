VisaNet : 2 steps

1) Authorization service 
2) Clearing and settlement service (batch processing)



The Authorization happens at the time of purchase, Clearing needs to happen within one day, and settlement happens within 2 days. 
Which means Authorization is synchronous communication and clearing and settlement can be Asynchronous.

`Kafka provides an asynchronous protocol for connecting programs together`

Therefore in my opinion, We wont be using kafka in the Authorization service, here we should have some synchronous communication say grpc?
And Clearing and settlement service can make use of Kafka. 

