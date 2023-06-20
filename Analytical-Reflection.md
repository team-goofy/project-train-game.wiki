Possible improvements that can be made in the future, when developing this project or a future project:

1. Use PATCH endpoints in the API, to update data in smaller patches to make sure the network bandwidth is not eaten up by tons of requests reaching the server. This could be especially useful when updating the trips.
2. Make use of Spring Boot WebFlux, in order to support non-blocking requests, and stream back pressure. Spring Boot WebFlux, would be very beneficial for the efficiency and scalability of workloads dealing with lots of latency and concurrency.

If our application would grow to a larger scale, we should take the above-mentioned technical improvements into consideration, as these would benefit our application’s performance
