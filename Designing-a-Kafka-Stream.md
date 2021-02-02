VisaNet : 2 steps/Use Cases

1) Authorization service - the client is still waiting for authorization and getting the transaction done
2) Clearing and settlement service (batch processing) - they are not expecting any response. and that is why it is event based streaming



The Authorization happens at the time of purchase, Clearing needs to happen within one day, and settlement happens within 2 days. 
Which means Authorization is synchronous communication and clearing and settlement can be Asynchronous.

`Kafka provides an asynchronous protocol for connecting programs together`

Therefore in my opinion, We wont be using kafka in the Authorization service, here we should have some synchronous communication say grpc?
And Clearing and settlement service can make use of Kafka. 

In my opinion, we will have to design a new kafka system, leveraging kafka connect to stream data with aerospike. There are some reasons for this :

1) If we use their already existing kafka system, we will be adding to their overhead. 
2) They probably want to have newer technology compared to existing kafka implementation(kafka streaming, kafka connect with some nosql DB- say aerospike). 

Designing Kafka Stream :




