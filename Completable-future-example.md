* Java SE 8 completable futures bring JavaScript promises to Java.
Compared to the older Java SE Future interface, completable
futures are non-blocking, lambda-friendly, and composable.
* These characteristics tend to be very important while asynchronously
invoking interrelated RESTful endpoints that are part of a
microservices-based system.
* These are the reasons the JAX-RS 2.1 client API has been adapted
to make use of completable futures. The following example
shows the feature.

* `CompletionStage<Assets>getAssets = client.target("assets/{ssn}").resolveTemplate("ssn",person.getSsn())
.request("application/json")
.rx()
.get(Assets.class);`
* `CompletionStage<Liabilities> getLiabilities = client.target("liabilities/{ssn}").resolveTemplate("ssn", person.getSsn())
.request("application/json")
.rx()
.get(Liabilities.class);`
* `Coverage coverage = getAssets.thenCombine(getLiabitities,(assets, liabilities) -> underwrite(assets,liabilities))
.toCompletableFuture().join();`
