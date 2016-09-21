# Forecast Trigger Responsibilities:
* Forecast Trigger is responsible to make the appropriate decision to run forecast or not, depending on the data made available to it.
* Basic Track mocks the decisions to show both stopping and moving foreword of control.
* **Advanced Track:** The advanced track will be using real time decisions again to make the decision to run forecasts or not.

# Storm Detection Specifications:
1. **Language/Framework:** JavaScript/Express
2. **Input:** The spatial clusters from the storm clustering microservice
3. **Output:** The decision in the boolean value set to a forecast flag in a _.json_ object
4. **Functionality:** This service randomly selects a value between 0 and 1, using the ternary operation logic provided and then sets and resets the forecast flag accordingly.
5. **Implementation Details:** Since this is being a basic track, we are just mocking it up to make the decision instead of using previous real time decisions to influence the final decision. The final output from the microservice would be a 
_.json_ object with a forecast flag and a value and sends it back to the API Gateway, who makes the call to the microservice
6. **Testing Details:** << testing details goes here >>