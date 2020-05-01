During development we overhauled the runtime environment twice, each much better than the last. The more features we wanted and the more serious we got during development, the more performant and featureful we needed our environment to be.

During early development we quickly changed the runtime environment to implement modding. This new environment took only a few weeks to complete and held up well for a couple months. Soon after optimizing the current runtime environment as much as we could, it didn't meet our expectations on what we wanted for performance. We wanted to overhaul the runtime environment again, but this time it was going to be big!

At this time we added `Cappuccino`, this was the library that handled the runtime by itself. After several months of working with the `Tiny C Compiler` and `Cappuccino`, it started to come together and we started testing performance. At the time of writing, on Windows its around `200,000` `print` blocks per second (not sure on `Arch Linux` yet). This `200,000` number can only go up as we have not "nit picked" though `Cappuccino` to make it run as fast as possible.

![](https://kikoho.ddns.net/ub-chart.png)