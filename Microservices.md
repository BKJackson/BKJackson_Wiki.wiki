

# Scaling Microservices with APIs    
[Why microservices need API management](https://cloud.google.com/apigee/resources/ebook/scaling-microservices-register/?int_source=website&int_medium=overview&int_campaign=na-apim-microservices&int_content=scaling-microservices-ebook) - From Google Cloud    

[Engineering Trade-Offs and The Netflix API Re-Architecture](https://medium.com/netflix-techblog/engineering-trade-offs-and-the-netflix-api-re-architecture-64f122b277dd) - How Netflix transitioned from a monolith to a microservices architecture (in 2016!)    


### The Netflix API - Notes from [here](https://medium.com/netflix-techblog/engineering-trade-offs-and-the-netflix-api-re-architecture-64f122b277dd)   
The Netflix API is the service that handles the (sign-up, discovery and playback) traffic from all devices from all users.  

The Netflix API is the “front door” to the Netflix ecosystem of microservices.  

As requests come from devices, the API provides the logic of composing calls to all services that are required to construct a response. It gathers whatever information it needs from the backend services, in whatever order needed, formats and filters the data as necessary, and returns the response.  

So, at its core, the Netflix API is an orchestration service that exposes coarse grained APIs by composing fined grained functionality provided by the microservices.  