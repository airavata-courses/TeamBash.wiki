# Run Weather Forecast Responsibilities:
* This microservice is responsible to run the weather forecasts depending on the decision made and the data forwarded by the Forecast trigger microservice. The data required by this service is sent by the API Gateway which sends it while making the call.
* Basic Track mocks it up and returns dummy forecast outputs.
* **Advanced Track:** Advanced Track will invoke Apache Airavata API to launch a WRF application and track progress.

# Storm Detection Specifications:
1. **Language/Framework:** JavaScript/Express
2. **Input:** The json object sent by the API Gateway containing the data required to run the weather forecasts.
3. **Output:** The output will be an _kml_ file containing the forecasts.
4. **Functionality:** This service reads the data sent by the API Gateway and then generates the dummy weather forecasts.
5. **Implementation Details:** Since this is being a basic track, we are just mocking it up to make the forecasts instead of invoking the Apache Airavata API to launch a WRF application and track progress and thenn generate the forecast. The final output from the microservice would be _kml_ data containing the forecast.
6. **Testing Details:** << testing details goes here >>